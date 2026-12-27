# core-mcp

Guestit's public MCP server and MCP App for finding destinations, searching
stays, reading details and comparing dated prices. Booking continues on the
Guestit website. The gem owns catalog queries, result mapping, quotas and
translations. The host supplies its public GraphQL schema and shared cache.
The gem has no Rails, database or Redis dependency.

## Installation

The gem requires Ruby 4.0 or newer. Add it to the host's Gemfile and run `bundle install`:

```ruby
gem 'core-mcp', github: 'guestitab/core-mcp', branch: 'production', require: 'core_mcp'
```

The lockfile pins the production commit. Development happens on `staging`;
`production` carries released versions. GitHub releases include the built `.gem`.

## Hosting

Mount `/mcp` in the host application. The gem handles a Rack request and returns
a `[status, headers, body]` response; it does not start a listener. This Rails
example assumes the application time zone is the booking time zone:

```ruby
configuration = CoreMcp::Config.new(
  schema: CoreSchema,
  cache: Rails.cache,
  web_origin: 'https://guestit.se',
  image_origins: ['https://images.example.com']
)
configuration.allowed_hosts = ['api.example.com']
configuration.error_reporter = ->(error, context) { MyErrorReporter.report(error, context) }

server = CoreMcp::Server.new(configuration:)
context = {
  ip_address: request.ip,
  user_agent: request.user_agent,
  ai_platform: nil,
  today: Time.zone.today
}
status, headers, body = server.call(request:, server_context: context)
```

Compute `today` on each request and use the client IP resolved by the host's
trusted-proxy configuration. Keep reloaded application classes in a request-scoped
configuration. The SDK adds tool-call `_meta` before the gem spends quota.

`allowed_hosts` names the API hosts accepted by the HTTP transport. A rejected
host or foreign `Origin` returns HTTP 403. `web_origin` and `image_origins`
instead control booking links and widget images; use origins with a scheme
and no path.

`CoreMcp::Catalog` executes fixed anonymous documents through `schema.execute`
and `schema.multiplex`. It reads `storedLocation`, `availableListings` and
`showListing`, maps their public data into the tool schemas, cleans HTML and
builds booking links from `web_origin`, canonical listing slugs and the requested
stay. GraphQL does not need to provide a website URL. The schema owns public visibility, availability and price
calculation. Destination lookup uses `storedLocation(query:, id:)`, which reads
local visible locations without a provider call. A query finds one location
with homes; an id checks that the requested location is visible.

`CoreMcp::Quota` uses `cache.increment(key, amount, expires_in:)`. Counters must
be shared between host processes and expire after 60 seconds. The limits are
30 calls per caller and 300 total. Every call reaching the quota check counts
toward the total. The host's `ai_platform` determines the caller counter:

- `nil` or blank: count by IP address.
- `'openai'` with a nonblank `openai/subject` string in `_meta`: count by subject.
- Any other nonblank platform, including `'openai'` without a usable subject:
  apply only the total limit.

Only set `ai_platform` from a trusted source. Guestit Core's edge blocks
client-supplied platform headers so they cannot bypass the IP limit.

Raise `CoreMcp::Error` for an expected tool refusal or
`CoreMcp::ArgumentError` for invalid inputs. Refusals become `isError` tool
results. Unexpected exceptions reach `error_reporter`; protocol refusals do
not. The default reporter writes the exception to stderr.

## Catalog tools

| Tool | Required arguments | Result |
|---|---|---|
| `resolve_destination` | `query` (city or area) | At most one Swedish destination. Use its `location_id` string for search. |
| `search_stays` | `location_id`, `num_guests` | Cards with featured amenities. Pass a card's `listing_slug` to the next tool. |
| `stay_details` | `listing_slug`, `num_guests` | All public amenities, house rules and cancellation policy. |
| `compare_stays` | `listing_slugs` (2–4 distinct slugs), `num_guests`, `start_date`, `end_date` | Details for the same trip, retaining missing or unavailable stays. |

All tools accept `locale` (`en` by default, or `sv`). For search and details,
supply both dates (`YYYY-MM-DD`) or neither. Without dates, a found stay has
`price.status: "dates_required"`. Quote `total_minor` only for an `estimated`
price. Amounts ending in `_minor` are in öre and the total already includes
fees. No tool reserves inventory.

Search filters `nightly_rate_min` and `nightly_rate_max` use indexed average
nightly rates in **SEK**, not öre or stay totals. Resend the filters on each
page. `pagination.total_count` counts index matches; the live availability
check can leave fewer cards than the requested `limit` (default 5, maximum 10).

Booking links preserve the locale, dates and guest count and add
`utm_medium=mcp`. The source is `openai` only when the host supplies the trusted
`ai_platform: 'openai'` context; otherwise it is `mcp`. Neither user-agent claims
nor tool-call metadata determine attribution. Links never contain a user or
session identifier.

## HTTP protocol

`CoreMcp::Server` builds a fresh SDK server and stateless Streamable HTTP transport for each request. It registers
only the four catalog tools and the shared widget, and advertises the MCP Apps extension. No session or guest
identity survives between requests. The SDK validates successful tool results against their declared output schemas.

- `POST /mcp` carries one JSON-RPC message, with `Content-Type: application/json` and a JSON-capable `Accept` header.
- Legacy clients initialize normally and send their negotiated `MCP-Protocol-Version` on later requests. The pinned
  SDK also supports its modern sessionless discovery lifecycle.
- Responses use JSON. Notifications receive the SDK's empty acknowledgement.
- `GET /mcp` returns `405`, since the endpoint does not offer an SSE notification stream.
- Legacy `DELETE /mcp` returns the SDK's stateless disconnect acknowledgement, `200` with `{"success":true}`.
  Modern clients have no session to terminate and receive `405`.
- The SDK limits each request body to 32 KiB and handles JSON, protocol, method and schema errors.

The host owns routing and HTTP rate limits. It can use
`CoreMcp::Server.rate_limited_response(retry_after:)` for the JSON-RPC refusal
and HTTP headers.

## Widget

The optional MCP App resource `ui://guestit/stays-v1.html` has MIME type `text/html;profile=mcp-app`. The same widget
renders search, detail and comparison results. A search renders inline as a carousel of up to ten cards with one
action each. Opening a stay or comparing stays asks the host for fullscreen when its `availableDisplayModes`
include it, and the widget returns to the cards when the host leaves fullscreen. Without fullscreen, details and
comparisons open inline with a Back button. After a detail read, a comparison or a booking link started in the
widget, it sends `ui/update-model-context`, so the model knows what the traveler looked at. Amounts and dates use
the host locale when it matches the result language, otherwise `en-GB` or `sv-SE`. Clients that do not render MCP
Apps can use the structured tool results and canonical listing links.

The widget header carries the Guestit logo. `serverInfo` carries the gem's `assets/icon.png` as a `data:` URI for hosts
that draw their own app label. The SDK leaves it out for protocol versions up to `2025-06-18`, so upload the same file
where a host's connector settings take an icon.

Tool refusals are plain sentences written for the model and shown in the widget. All MCP translations ship in the
gem under `core_mcp`, including input, catalog and quota messages. Argument refusals are English only.
The catalog's busy and failure messages follow the request locale. The widget replaces SDK schema errors with
its own request-error label.

The MCP server version is `1.0.0`; the Ruby gem has its own version.

## Connecting a client

With the host running on port 3001, choose one discovery flow. Both return the
four [catalog tools](#catalog-tools) in `result.tools`.

### Sessionless discovery

For protocol `2026-07-28`, send `tools/list` directly. Include the method header
and repeat the protocol version in `_meta`:

```sh
curl http://localhost:3001/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -H 'MCP-Method: tools/list' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
```

### Legacy discovery

Negotiate the protocol version first:

```sh
curl http://localhost:3001/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"catalog-check","version":"1.0"}}}'
```

Use the returned `result.protocolVersion` on later requests (`2025-11-25` here):

```sh
curl http://localhost:3001/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

## Development

Use the Ruby version in [.ruby-version](.ruby-version) and Bun version in
[package.json](package.json). For Ruby-only specs, run `bundle install` and
`bundle exec rspec spec/core_mcp`. For the full checks, including WebKit:

```sh
bundle install
bun install --frozen-lockfile
bin/playwright install webkit
bundle exec rake
bundle exec rbs collection install
bundle exec steep check --no-daemon -j 2
```

On Linux, `bin/playwright install --with-deps webkit` also installs system
dependencies, as in [CI](.github/workflows/test.yml). The default Rake task
runs RSpec and RuboCop.

Browser specs in `spec/features/stays_spec.rb` run in WebKit against
`spec/fixtures/mcp/host.html.erb`. The host embeds the actual widget and supplies
MCP Apps messages and tool responses. These specs check result updates, details,
comparisons, booking links with dates and guests, errors and host interactions
without Rails, a Core database or live provider calls. Core keeps request specs
for its endpoint and Ruby integration specs against its real public GraphQL schema.

Build and check the same local artifact, even if older gems are present:

```sh
gem build core-mcp.gemspec --output core-mcp.gem
bundle exec ruby script/check_package.rb core-mcp.gem
```

The check unpacks the gem, installs its runtime dependencies from the local
cache and verifies that the gem and English and Swedish translations load
without Rails.

Released under the [MIT License](LICENSE).
