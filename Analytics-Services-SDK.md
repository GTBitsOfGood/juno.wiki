<p>Welcome to Juno's Analytics Service! This guide will walk you through the steps required to integrate Juno's analytics microservice into your project. 

By following this documentation, your team will be able to set up, configure, and track user behavior events — such as page visits, clicks, form inputs, and custom events — directly through Juno's SDK.</p>
<p>This guide will focus solely on the Analytics Service SDK interactions. If you are interested in interacting with the Juno API via REST, please refer to the <a href="https://api-gateway.whitesmoke-cea9a269.eastus.azurecontainerapps.io/docs#/">Juno Documentation</a>. When a new release of Juno is deployed, all documentation will be automatically regenerated to ensure it stays up to date.</p>
<h3>Prerequisites</h3>
<ol>
<li><strong>Access to Juno</strong>: Ensure you have access to the Juno SDK. You'll need an API key specific to your project to interact with the analytics service.</li>
<li><strong>Project Registration</strong>: Your project should already be registered in Juno. If it's not, please refer to the <a href="https://www.notion.so/External-Infra-Project-Registration-Guide-a256b53789b444aa9d93a3caf27bff88?pvs=21">Infra Project Registration Guide</a> to get set up.</li>
<li><strong>API Key</strong>: You will need an API key generated for your project. This key allows you to authenticate API requests and encodes your project ID and target environment.</li>
<li><strong>Install and Import Juno SDK:</strong></li>
</ol>
<pre><code class="language-bash">npm install juno-sdk # for projects using npm
pnpm add juno-sdk # for projects using pnpm
yarn add juno-sdk # for projects using yarn
bun install juno-sdk # for projects using bun
</code></pre>
<pre><code class="language-jsx">import juno from &quot;juno-sdk&quot;;

// Call this somewhere in your program before using any of Juno's services
juno.init({
  apiKey: &quot;&lt;your api key&gt;&quot;,
  baseUrl: &quot;&lt;base url of running juno instance&gt;&quot;
});

// We can then call any of the service methods, e.g. analytics, file services
</code></pre>
<h3>Data Models</h3>
<p>Please take a moment to review the model structure of the Analytics Service. The Analytics Service tracks user interactions using the following hierarchy:</p>
<ul>
<li><strong>Analytics Config</strong>: associates your project with an analytics provider using a <code>clientAnalyticsKey</code> and a <code>serverAnalyticsKey</code>. Each config is scoped to a specific project environment (development, staging, production, etc.)</li>
<li><strong>Event</strong>: a record of a user interaction captured at a specific point in time. Events include a <code>projectId</code>, <code>environment</code>, timestamps, and event-specific properties</li>
<li><strong>Event Type</strong> (for custom events): defines the shape of a custom event by specifying a <code>category</code>, <code>subcategory</code>, and list of allowed property names</li>
<li><strong>Graph Type</strong> (for custom events): defines how a custom event type's data should be visualized, including axis properties and graph style</li>
</ul>
<p>The Analytics Service supports four built-in event types:</p>

Event Type | Purpose | Key Properties
-- | -- | --
Click Event | Tracks when a user clicks on a UI element | objectId, userId
Visit Event | Tracks when a user visits a page | pageUrl, userId
Input Event | Tracks when a user types into an input field | objectId, userId, textValue
Custom Event | Tracks arbitrary application-defined interactions | category, subcategory, properties (object)


<h3>Step 1: Configure the Analytics Service</h3>
<p>Before logging any events, you need to create an analytics configuration for your project. This configuration links your project to your analytics provider by storing a <code>clientAnalyticsKey</code> and a <code>serverAnalyticsKey</code>.</p>
<p><code>The analytics config is scoped to your project and environment, which are automatically extracted from your API key.</code></p>
<h3>Create an Analytics Config</h3>
<pre><code class="language-jsx">const config = {
  clientAnalyticsKey: &quot;my-client-key&quot;,  // Don't store these in plaintext
  serverAnalyticsKey: &quot;my-server-key&quot;,  // Don't store these in plaintext
};

juno.analyticsConfig.createAnalyticsConfig(config);

// If successful, you will receive an AnalyticsConfigResponse object
</code></pre>
<p>Some methods on the Analytics Service accept an optional <code>credentials</code> parameter. This lets you pass a user JWT and/or project ID as request headers, which is useful in authenticated or multi-tenant contexts:</p>
<pre><code class="language-tsx">const credentials = {
  userJwt: &quot;&lt;user-jwt-token&gt;&quot;,   // optional: passed as X-User-JWT header
  projectId: 42,                  // optional: passed as X-Project-Id header
};

juno.analyticsConfig.createAnalyticsConfig(config, credentials);
</code></pre>
<p>If successful, you should receive an analytics config with the following structure:</p>
<pre><code class="language-tsx">{
  // Analytics config ID
  'id': number;

  // The environment associated with this config (e.g. &quot;production&quot;)
  'environment': string;

  // The server-side analytics key
  'serverAnalyticsKey': string;

  // The client-side analytics key
  'clientAnalyticsKey': string;
}
</code></pre>
<p>Example value:</p>
<pre><code class="language-tsx">{
  &quot;id&quot;: 1,
  &quot;environment&quot;: &quot;production&quot;,
  &quot;serverAnalyticsKey&quot;: &quot;my-server-key&quot;,
  &quot;clientAnalyticsKey&quot;: &quot;my-client-key&quot;
}
</code></pre>
<h3>View an Existing Analytics Config</h3>
<p>You can retrieve an existing analytics configuration by providing your project ID:</p>
<pre><code class="language-jsx">const projectId: string = &quot;42&quot;;
juno.analyticsConfig.getAnalyticsConfig(projectId);
</code></pre>
<p>This returns the same <code>AnalyticsConfigResponse</code> structure shown above.</p>
<h3>Update an Analytics Config</h3>
<p>You can update either or both analytics keys for an existing config. Both fields are optional — only the fields you provide will be updated:</p>
<pre><code class="language-jsx">const projectId: string = &quot;42&quot;;
const updates = {
  clientAnalyticsKey: &quot;my-new-client-key&quot;,  // optional
  serverAnalyticsKey: &quot;my-new-server-key&quot;,  // optional
};

juno.analyticsConfig.updateAnalyticsConfig(projectId, updates);
</code></pre>
<h3>Delete an Analytics Config</h3>
<p>To remove the analytics configuration for a project:</p>
<pre><code class="language-jsx">const projectId: string = &quot;42&quot;;
juno.analyticsConfig.deleteAnalyticsConfig(projectId);
</code></pre>
<p>If successful, the deleted config object will be returned.</p>
<h3>Step 2: Log Events</h3>
<p>Once your analytics configuration is set up, you can start logging user interaction events. Juno supports four event types: click, visit, input, and custom.</p>
<h3>Log a Click Event</h3>
<p>Use this method to record when a user clicks on a UI element such as a button, link, or card.</p>
<p>Required fields:</p>
<ul>
<li><code>objectId</code> — the ID of the element that was clicked</li>
<li><code>userId</code> — the ID of the user who performed the click</li>
</ul>
<pre><code class="language-jsx">const clickEvent = {
  objectId: &quot;btn-submit&quot;,
  userId: &quot;user-001&quot;,
};

juno.analytics.logClickEvent(clickEvent);
</code></pre>
<p>If successful, you will receive a <code>ClickEventResponse</code>:</p>
<pre><code class="language-tsx">{
  // Unique event ID
  'id': string;

  // Event category (set by Juno)
  'category': string;

  // Event subcategory (set by Juno)
  'subcategory': string;

  // Your project ID
  'projectId': string;

  // The environment this event was logged in
  'environment': string;

  // ISO timestamp of when the event was created
  'createdAt': string;

  // ISO timestamp of when the event was last updated
  'updatedAt': string;

  // The properties specific to this event type
  'eventProperties': {
    'objectId': string;
    'userId': string;
  };
}
</code></pre>
<h3>Log a Visit Event</h3>
<p>Use this method to record when a user visits or navigates to a page in your application.</p>
<p>Required fields:</p>
<ul>
<li><code>pageUrl</code> — the URL of the page that was visited</li>
<li><code>userId</code> — the ID of the user who visited the page</li>
</ul>
<pre><code class="language-jsx">const visitEvent = {
  pageUrl: &quot;/dashboard&quot;,
  userId: &quot;user-001&quot;,
};

juno.analytics.logVisitEvent(visitEvent);
</code></pre>
<p>If successful, you will receive a <code>VisitEventResponse</code>:</p>
<pre><code class="language-tsx">{
  'id': string;
  'category': string;
  'subcategory': string;
  'projectId': string;
  'environment': string;
  'createdAt': string;
  'updatedAt': string;
  'eventProperties': {
    'pageUrl': string;
    'userId': string;
  };
}
</code></pre>
<h3>Log an Input Event</h3>
<p>Use this method to record when a user types into a form field or other input element.</p>
<p>Required fields:</p>
<ul>
<li><code>objectId</code> — the ID of the input element</li>
<li><code>userId</code> — the ID of the user who interacted with the input</li>
<li><code>textValue</code> — the text entered by the user</li>
</ul>
<pre><code class="language-jsx">const inputEvent = {
  objectId: &quot;search-bar&quot;,
  userId: &quot;user-001&quot;,
  textValue: &quot;fundraising campaigns&quot;,
};

juno.analytics.logInputEvent(inputEvent);
</code></pre>
<p>If successful, you will receive an <code>InputEventResponse</code>:</p>
<pre><code class="language-tsx">{
  'id': string;
  'category': string;
  'subcategory': string;
  'projectId': string;
  'environment': string;
  'createdAt': string;
  'updatedAt': string;
  'eventProperties': {
    'objectId': string;
    'userId': string;
    'textValue': string;
  };
}
</code></pre>
<h3>Log a Custom Event</h3>
<p>Use this method to track application-specific interactions that do not fit into the built-in event types. Custom events are organized by <code>category</code> and <code>subcategory</code>, and can carry arbitrary <code>properties</code>.</p>
<p>Required fields:</p>
<ul>
<li><code>category</code> — a high-level grouping for the event (e.g. <code>&quot;donations&quot;</code>)</li>
<li><code>subcategory</code> — a more specific label within the category (e.g. <code>&quot;completed&quot;</code>)</li>
<li><code>properties</code> — a freeform object containing any additional data you want to capture</li>
</ul>
<pre><code class="language-jsx">const customEvent = {
  category: &quot;donations&quot;,
  subcategory: &quot;completed&quot;,
  properties: {
    amount: 50,
    currency: &quot;USD&quot;,
    campaignId: &quot;camp-101&quot;,
  },
};

juno.analytics.logCustomEvent(customEvent);
</code></pre>
<p>If successful, you will receive a <code>CustomEventResponse</code>:</p>
<pre><code class="language-tsx">{
  // Unique event ID
  'id': string;

  // ID of the custom event type this event belongs to
  'eventTypeId': string;

  // Your project ID
  'projectId': string;

  // The environment this event was logged in
  'environment': string;

  // ISO timestamp of when the event was created
  'createdAt': string;

  // ISO timestamp of when the event was last updated
  'updatedAt': string;

  // The freeform properties passed when logging this event
  'properties': object;
}
</code></pre>
<h3>Step 3: Retrieve Events with Pagination</h3>
<p>Juno provides paginated retrieval methods for all event types using cursor-based pagination. This is the recommended approach when working with large datasets, as it lets you fetch events page by page.</p>
<p><strong>How cursor-based pagination works:</strong></p>
<ul>
<li>Each response includes an <code>afterId</code> field, which is the ID of the last event in the current page</li>
<li>To fetch the next page, pass this <code>afterId</code> value as the <code>afterId</code> parameter in your next request</li>
<li>When there are no more events, <code>afterId</code> will be empty or null</li>
</ul>
<p>Shared optional parameters for all paginated methods:</p>
<ul>
<li><code>afterId</code> — cursor from the previous response; omit for the first page</li>
<li><code>environment</code> — filter by environment (e.g. <code>&quot;production&quot;</code>)</li>
<li><code>limit</code> — maximum number of events to return per page</li>
<li><code>afterTime</code> — only return events created after this ISO timestamp</li>
</ul>
<h3>Get Click Events (Paginated)</h3>
<pre><code class="language-jsx">// First page
const firstPage = await juno.analytics.getClickEventsPaginated({
  projectName: &quot;my-project&quot;,
  limit: 20,
});

// Next page using the cursor from the previous response
const nextPage = await juno.analytics.getClickEventsPaginated({
  projectName: &quot;my-project&quot;,
  afterId: firstPage.afterId,
  limit: 20,
});
</code></pre>
<p>If successful, you will receive a <code>GetClickEventsResponse</code>:</p>
<pre><code class="language-tsx">{
  // Array of click events for this page
  'events': Array&lt;ClickEventResponse&gt;;

  // Cursor to use as afterId for the next page request
  'afterId': string;
}
</code></pre>
<h3>Get Visit Events (Paginated)</h3>
<pre><code class="language-jsx">const response = await juno.analytics.getVisitEventsPaginated({
  projectName: &quot;my-project&quot;,
  environment: &quot;production&quot;,
  limit: 50,
});
</code></pre>
<p>Returns a <code>GetVisitEventsResponse</code> with the same structure as above (<code>events</code> array and <code>afterId</code> cursor).</p>
<h3>Get Input Events (Paginated)</h3>
<pre><code class="language-jsx">const response = await juno.analytics.getInputEventsPaginated({
  projectName: &quot;my-project&quot;,
  afterTime: &quot;2025-01-01T00:00:00.000Z&quot;,
  limit: 25,
});
</code></pre>
<p>Returns a <code>GetInputEventsResponse</code> with the same structure (<code>events</code> array and <code>afterId</code> cursor).</p>
<h3>Get Custom Events (Paginated)</h3>
<p>Custom event pagination requires two additional required fields to filter by event type:</p>
<ul>
<li><code>category</code> — the category of the custom events to retrieve</li>
<li><code>subcategory</code> — the subcategory of the custom events to retrieve</li>
</ul>
<pre><code class="language-jsx">const response = await juno.analytics.getCustomEventsPaginated({
  projectName: &quot;my-project&quot;,
  category: &quot;donations&quot;,
  subcategory: &quot;completed&quot;,
  limit: 20,
});
</code></pre>
<p>Returns a <code>GetCustomEventsResponse</code> with the same structure (<code>events</code> array and <code>afterId</code> cursor).</p>
<h3>Step 4: Retrieve All Events</h3>
<p>If you want to fetch all events for a project at once rather than page by page, Juno provides bulk retrieval methods. These methods support optional time and limit filters, and also accept an optional <code>credentials</code> parameter.</p>
<p><strong>Note:</strong> For large datasets, prefer the paginated methods from Step 3 to avoid performance issues.</p>
<p>Optional parameters for all bulk retrieval methods:</p>
<ul>
<li><code>afterTime</code> — only return events created after this ISO timestamp (useful for incremental syncs)</li>
<li><code>limit</code> — cap the total number of events returned</li>
</ul>
<h3>Get All Click Events</h3>
<pre><code class="language-jsx">const response = await juno.analytics.getAllClickEvents({
  projectName: &quot;my-project&quot;,
  afterTime: &quot;2025-01-01T00:00:00.000Z&quot;,
  limit: 500,
});

// response.events is an Array&lt;ClickEventResponse&gt;
</code></pre>
<h3>Get All Visit Events</h3>
<pre><code class="language-jsx">const response = await juno.analytics.getAllVisitEvents({
  projectName: &quot;my-project&quot;,
});

// response.events is an Array&lt;VisitEventResponse&gt;
</code></pre>
<h3>Get All Input Events</h3>
<pre><code class="language-jsx">const response = await juno.analytics.getAllInputEvents({
  projectName: &quot;my-project&quot;,
  limit: 100,
});

// response.events is an Array&lt;InputEventResponse&gt;
</code></pre>
<h3>Get All Custom Events</h3>
<p>Bulk custom event retrieval also requires <code>category</code> and <code>subcategory</code> to filter by event type:</p>
<pre><code class="language-jsx">const response = await juno.analytics.getAllCustomEvents({
  projectName: &quot;my-project&quot;,
  category: &quot;donations&quot;,
  subcategory: &quot;completed&quot;,
});

// response.events is an Array&lt;CustomEventResponse&gt;
</code></pre>
<p>All four methods above return a response object containing an <code>events</code> array of the corresponding event response type.</p>
<h3>Step 5: Manage Custom Event Types and Graph Types</h3>
<p>Juno automatically creates <strong>custom event types</strong> when you log custom events. Each unique <code>category</code> + <code>subcategory</code> combination registered under your project becomes its own event type. You can retrieve these event types and inspect the graph visualizations configured for them.</p>
<h3>Get Custom Event Types for a Project</h3>
<p>This method returns all custom event types that have been registered for a project:</p>
<pre><code class="language-jsx">const response = await juno.analytics.getCustomEventTypesByProject(&quot;my-project&quot;);

// response.eventTypes is an Array&lt;CustomEventTypeResponse&gt;
</code></pre>
<p>Each <code>CustomEventTypeResponse</code> has the following structure:</p>
<pre><code class="language-tsx">{
  // Unique ID for this custom event type
  'id': string;

  // The category this event type belongs to
  'category': string;

  // The subcategory this event type belongs to
  'subcategory': string;

  // List of property names associated with this event type
  'properties': Array&lt;string&gt;;

  // The project this event type belongs to
  'projectId': string;
}
</code></pre>
<p>Example value:</p>
<pre><code class="language-tsx">{
  &quot;id&quot;: &quot;evt-type-001&quot;,
  &quot;category&quot;: &quot;donations&quot;,
  &quot;subcategory&quot;: &quot;completed&quot;,
  &quot;properties&quot;: [&quot;amount&quot;, &quot;currency&quot;, &quot;campaignId&quot;],
  &quot;projectId&quot;: &quot;42&quot;
}
</code></pre>
<h3>Get Graph Types for a Custom Event Type</h3>
<p>Once you have the ID of a custom event type, you can retrieve any graph visualizations configured for it. These graph types define how the event data should be displayed on a dashboard.</p>
<pre><code class="language-jsx">const response = await juno.analytics.getCustomGraphTypesById({
  projectName: &quot;my-project&quot;,
  eventTypeId: &quot;evt-type-001&quot;,
});

// response.graphs is an Array&lt;CustomGraphType&gt;
</code></pre>
<p>Each <code>CustomGraphType</code> has the following structure:</p>
<pre><code class="language-tsx">{
  // Unique ID for this graph type
  'id': string;

  // The custom event type this graph is associated with
  'eventTypeId': string;

  // The project this graph belongs to
  'projectId': string;

  // Display title for the graph
  'graphTitle': string;

  // The event property to use for the X axis
  'xProperty': string;

  // The event property to use for the Y axis
  'yProperty': string;

  // The type of graph (e.g. &quot;bar&quot;, &quot;line&quot;)
  'graphType': string;

  // A caption displayed beneath the graph
  'caption': string;
}
</code></pre>
<p>Example value:</p>
<pre><code class="language-tsx">{
  &quot;id&quot;: &quot;graph-001&quot;,
  &quot;eventTypeId&quot;: &quot;evt-type-001&quot;,
  &quot;projectId&quot;: &quot;42&quot;,
  &quot;graphTitle&quot;: &quot;Donations Over Time&quot;,
  &quot;xProperty&quot;: &quot;createdAt&quot;,
  &quot;yProperty&quot;: &quot;amount&quot;,
  &quot;graphType&quot;: &quot;line&quot;,
  &quot;caption&quot;: &quot;Total donations completed per day&quot;
}
</code></pre>
<h3>Step 6: Error Handling</h3>
<p><code>@ApiUnauthorizedResponse</code></p>
<p>→ Make sure your API key has the permission to perform the action.</p>
<p><code>@ApiBadRequestResponse</code></p>
<p>→ Make sure your input arguments have correct typings and contain all required fields.</p>
<p>→ Make sure <code>projectName</code> and <code>projectId</code> values reference a project that exists in Juno.</p>
<p>→ Make sure <code>category</code> and <code>subcategory</code> are non-empty strings when logging or retrieving custom events.</p>
<p><code>@ApiNotFoundResponse</code></p>
<p>→ Make sure any provided ID or name exists in Juno when retrieving data or associating an object with other objects.</p>
<p><code>@ApiInternalServerErrorResponse</code></p>
<p>→ A problem occurred on Juno's side. If this happens, please contact support.</p>
<p>For a full list of possible error codes and detailed descriptions, please refer to the <a href="https://api-gateway.whitesmoke-cea9a269.eastus.azurecontainerapps.io/docs#/">Juno Documentation</a> or contact the infra team for more information.</p>
<h3>Infra Support</h3>
<p>If you encounter any issues or need help, you can reach out through the following channels:</p>
<ul>
<li><strong>Slack</strong>: Join the <code>#gt-infra-support</code> channel for real-time assistance.</li>
</ul>
<h3>Conclusion</h3>
<p>You are now ready to integrate Juno's Analytics Service into your project! You can log user events, retrieve event history with pagination, and inspect custom event types and graph configurations. For more advanced configurations or questions, refer to the <a href="https://api-gateway.whitesmoke-cea9a269.eastus.azurecontainerapps.io/docs#/">Juno Documentation</a> or reach out to the infra team for support.</p>
<!-- notionvc: 9beffaf0-bcfb-4ad9-b55b-62cfb2d9b352 -->Welcome to Juno's Analytics Service! This guide will walk you through the steps required to integrate Juno's analytics microservice into your project. By following this documentation, your team will be able to set up, configure, and track user behavior events — such as page visits, clicks, form inputs, and custom events — directly through Juno's SDK.

This guide will focus solely on the Analytics Service SDK interactions. If you are interested in interacting with the Juno API via REST, please refer to the [Juno Documentation](https://api-gateway.whitesmoke-cea9a269.eastus.azurecontainerapps.io/docs#/). When a new release of Juno is deployed, all documentation will be automatically regenerated to ensure it stays up to date.

### Prerequisites

1. **Access to Juno**: Ensure you have access to the Juno SDK. You'll need an API key specific to your project to interact with the analytics service.
2. **Project Registration**: Your project should already be registered in Juno. If it's not, please refer to the [Infra Project Registration Guide](https://www.notion.so/External-Infra-Project-Registration-Guide-a256b53789b444aa9d93a3caf27bff88?pvs=21) to get set up.
3. **API Key**: You will need an API key generated for your project. This key allows you to authenticate API requests and encodes your project ID and target environment.
4. **Install and Import Juno SDK:**

```bash
npm install juno-sdk # for projects using npm
pnpm add juno-sdk # for projects using pnpm
yarn add juno-sdk # for projects using yarn
bun install juno-sdk # for projects using bun
```

```jsx
import juno from "juno-sdk";

// Call this somewhere in your program before using any of Juno's services
juno.init({
  apiKey: "<your api key>",
  baseUrl: "<base url of running juno instance>"
});

// We can then call any of the service methods, e.g. analytics, file services
```

### Data Models

Please take a moment to review the model structure of the Analytics Service. The Analytics Service tracks user interactions using the following hierarchy:

- **Analytics Config**: associates your project with an analytics provider using a `clientAnalyticsKey` and a `serverAnalyticsKey`. Each config is scoped to a specific project environment (development, staging, production, etc.)
- **Event**: a record of a user interaction captured at a specific point in time. Events include a `projectId`, `environment`, timestamps, and event-specific properties
- **Event Type** (for custom events): defines the shape of a custom event by specifying a `category`, `subcategory`, and list of allowed property names
- **Graph Type** (for custom events): defines how a custom event type's data should be visualized, including axis properties and graph style

The Analytics Service supports four built-in event types:

| Event Type | Purpose | Key Properties |
| --- | --- | --- |
| **Click Event** | Tracks when a user clicks on a UI element | `objectId`, `userId` |
| **Visit Event** | Tracks when a user visits a page | `pageUrl`, `userId` |
| **Input Event** | Tracks when a user types into an input field | `objectId`, `userId`, `textValue` |
| **Custom Event** | Tracks arbitrary application-defined interactions | `category`, `subcategory`, `properties` (object) |

### Step 1: Configure the Analytics Service

Before logging any events, you need to create an analytics configuration for your project. This configuration links your project to your analytics provider by storing a `clientAnalyticsKey` and a `serverAnalyticsKey`.

`The analytics config is scoped to your project and environment, which are automatically extracted from your API key.`

### Create an Analytics Config

```jsx
const config = {
  clientAnalyticsKey: "my-client-key",  // Don't store these in plaintext
  serverAnalyticsKey: "my-server-key",  // Don't store these in plaintext
};

juno.analyticsConfig.createAnalyticsConfig(config);

// If successful, you will receive an AnalyticsConfigResponse object
```

Some methods on the Analytics Service accept an optional `credentials` parameter. This lets you pass a user JWT and/or project ID as request headers, which is useful in authenticated or multi-tenant contexts:

```tsx
const credentials = {
  userJwt: "<user-jwt-token>",   // optional: passed as X-User-JWT header
  projectId: 42,                  // optional: passed as X-Project-Id header
};

juno.analyticsConfig.createAnalyticsConfig(config, credentials);
```

If successful, you should receive an analytics config with the following structure:

```tsx
{
  // Analytics config ID
  'id': number;

  // The environment associated with this config (e.g. "production")
  'environment': string;

  // The server-side analytics key
  'serverAnalyticsKey': string;

  // The client-side analytics key
  'clientAnalyticsKey': string;
}
```

Example value:

```tsx
{
  "id": 1,
  "environment": "production",
  "serverAnalyticsKey": "my-server-key",
  "clientAnalyticsKey": "my-client-key"
}
```

### View an Existing Analytics Config

You can retrieve an existing analytics configuration by providing your project ID:

```jsx
const projectId: string = "42";
juno.analyticsConfig.getAnalyticsConfig(projectId);
```

This returns the same `AnalyticsConfigResponse` structure shown above.

### Update an Analytics Config

You can update either or both analytics keys for an existing config. Both fields are optional — only the fields you provide will be updated:

```jsx
const projectId: string = "42";
const updates = {
  clientAnalyticsKey: "my-new-client-key",  // optional
  serverAnalyticsKey: "my-new-server-key",  // optional
};

juno.analyticsConfig.updateAnalyticsConfig(projectId, updates);
```

### Delete an Analytics Config

To remove the analytics configuration for a project:

```jsx
const projectId: string = "42";
juno.analyticsConfig.deleteAnalyticsConfig(projectId);
```

If successful, the deleted config object will be returned.

### Step 2: Log Events

Once your analytics configuration is set up, you can start logging user interaction events. Juno supports four event types: click, visit, input, and custom.

### Log a Click Event

Use this method to record when a user clicks on a UI element such as a button, link, or card.

Required fields:

- `objectId` — the ID of the element that was clicked
- `userId` — the ID of the user who performed the click

```jsx
const clickEvent = {
  objectId: "btn-submit",
  userId: "user-001",
};

juno.analytics.logClickEvent(clickEvent);
```

If successful, you will receive a `ClickEventResponse`:

```tsx
{
  // Unique event ID
  'id': string;

  // Event category (set by Juno)
  'category': string;

  // Event subcategory (set by Juno)
  'subcategory': string;

  // Your project ID
  'projectId': string;

  // The environment this event was logged in
  'environment': string;

  // ISO timestamp of when the event was created
  'createdAt': string;

  // ISO timestamp of when the event was last updated
  'updatedAt': string;

  // The properties specific to this event type
  'eventProperties': {
    'objectId': string;
    'userId': string;
  };
}
```

### Log a Visit Event

Use this method to record when a user visits or navigates to a page in your application.

Required fields:

- `pageUrl` — the URL of the page that was visited
- `userId` — the ID of the user who visited the page

```jsx
const visitEvent = {
  pageUrl: "/dashboard",
  userId: "user-001",
};

juno.analytics.logVisitEvent(visitEvent);
```

If successful, you will receive a `VisitEventResponse`:

```tsx
{
  'id': string;
  'category': string;
  'subcategory': string;
  'projectId': string;
  'environment': string;
  'createdAt': string;
  'updatedAt': string;
  'eventProperties': {
    'pageUrl': string;
    'userId': string;
  };
}
```

### Log an Input Event

Use this method to record when a user types into a form field or other input element.

Required fields:

- `objectId` — the ID of the input element
- `userId` — the ID of the user who interacted with the input
- `textValue` — the text entered by the user

```jsx
const inputEvent = {
  objectId: "search-bar",
  userId: "user-001",
  textValue: "fundraising campaigns",
};

juno.analytics.logInputEvent(inputEvent);
```

If successful, you will receive an `InputEventResponse`:

```tsx
{
  'id': string;
  'category': string;
  'subcategory': string;
  'projectId': string;
  'environment': string;
  'createdAt': string;
  'updatedAt': string;
  'eventProperties': {
    'objectId': string;
    'userId': string;
    'textValue': string;
  };
}
```

### Log a Custom Event

Use this method to track application-specific interactions that do not fit into the built-in event types. Custom events are organized by `category` and `subcategory`, and can carry arbitrary `properties`.

Required fields:

- `category` — a high-level grouping for the event (e.g. `"donations"`)
- `subcategory` — a more specific label within the category (e.g. `"completed"`)
- `properties` — a freeform object containing any additional data you want to capture

```jsx
const customEvent = {
  category: "donations",
  subcategory: "completed",
  properties: {
    amount: 50,
    currency: "USD",
    campaignId: "camp-101",
  },
};

juno.analytics.logCustomEvent(customEvent);
```

If successful, you will receive a `CustomEventResponse`:

```tsx
{
  // Unique event ID
  'id': string;

  // ID of the custom event type this event belongs to
  'eventTypeId': string;

  // Your project ID
  'projectId': string;

  // The environment this event was logged in
  'environment': string;

  // ISO timestamp of when the event was created
  'createdAt': string;

  // ISO timestamp of when the event was last updated
  'updatedAt': string;

  // The freeform properties passed when logging this event
  'properties': object;
}
```

### Step 3: Retrieve Events with Pagination

Juno provides paginated retrieval methods for all event types using cursor-based pagination. This is the recommended approach when working with large datasets, as it lets you fetch events page by page.

**How cursor-based pagination works:**

- Each response includes an `afterId` field, which is the ID of the last event in the current page
- To fetch the next page, pass this `afterId` value as the `afterId` parameter in your next request
- When there are no more events, `afterId` will be empty or null

Shared optional parameters for all paginated methods:

- `afterId` — cursor from the previous response; omit for the first page
- `environment` — filter by environment (e.g. `"production"`)
- `limit` — maximum number of events to return per page
- `afterTime` — only return events created after this ISO timestamp

### Get Click Events (Paginated)

```jsx
// First page
const firstPage = await juno.analytics.getClickEventsPaginated({
  projectName: "my-project",
  limit: 20,
});

// Next page using the cursor from the previous response
const nextPage = await juno.analytics.getClickEventsPaginated({
  projectName: "my-project",
  afterId: firstPage.afterId,
  limit: 20,
});
```

If successful, you will receive a `GetClickEventsResponse`:

```tsx
{
  // Array of click events for this page
  'events': Array<ClickEventResponse>;

  // Cursor to use as afterId for the next page request
  'afterId': string;
}
```

### Get Visit Events (Paginated)

```jsx
const response = await juno.analytics.getVisitEventsPaginated({
  projectName: "my-project",
  environment: "production",
  limit: 50,
});
```

Returns a `GetVisitEventsResponse` with the same structure as above (`events` array and `afterId` cursor).

### Get Input Events (Paginated)

```jsx
const response = await juno.analytics.getInputEventsPaginated({
  projectName: "my-project",
  afterTime: "2025-01-01T00:00:00.000Z",
  limit: 25,
});
```

Returns a `GetInputEventsResponse` with the same structure (`events` array and `afterId` cursor).

### Get Custom Events (Paginated)

Custom event pagination requires two additional required fields to filter by event type:

- `category` — the category of the custom events to retrieve
- `subcategory` — the subcategory of the custom events to retrieve

```jsx
const response = await juno.analytics.getCustomEventsPaginated({
  projectName: "my-project",
  category: "donations",
  subcategory: "completed",
  limit: 20,
});
```

Returns a `GetCustomEventsResponse` with the same structure (`events` array and `afterId` cursor).

### Step 4: Retrieve All Events

If you want to fetch all events for a project at once rather than page by page, Juno provides bulk retrieval methods. These methods support optional time and limit filters, and also accept an optional `credentials` parameter.

**Note:** For large datasets, prefer the paginated methods from Step 3 to avoid performance issues.

Optional parameters for all bulk retrieval methods:

- `afterTime` — only return events created after this ISO timestamp (useful for incremental syncs)
- `limit` — cap the total number of events returned

### Get All Click Events

```jsx
const response = await juno.analytics.getAllClickEvents({
  projectName: "my-project",
  afterTime: "2025-01-01T00:00:00.000Z",
  limit: 500,
});

// response.events is an Array<ClickEventResponse>
```

### Get All Visit Events

```jsx
const response = await juno.analytics.getAllVisitEvents({
  projectName: "my-project",
});

// response.events is an Array<VisitEventResponse>
```

### Get All Input Events

```jsx
const response = await juno.analytics.getAllInputEvents({
  projectName: "my-project",
  limit: 100,
});

// response.events is an Array<InputEventResponse>
```

### Get All Custom Events

Bulk custom event retrieval also requires `category` and `subcategory` to filter by event type:

```jsx
const response = await juno.analytics.getAllCustomEvents({
  projectName: "my-project",
  category: "donations",
  subcategory: "completed",
});

// response.events is an Array<CustomEventResponse>
```

All four methods above return a response object containing an `events` array of the corresponding event response type.

### Step 5: Manage Custom Event Types and Graph Types

Juno automatically creates **custom event types** when you log custom events. Each unique `category` + `subcategory` combination registered under your project becomes its own event type. You can retrieve these event types and inspect the graph visualizations configured for them.

### Get Custom Event Types for a Project

This method returns all custom event types that have been registered for a project:

```jsx
const response = await juno.analytics.getCustomEventTypesByProject("my-project");

// response.eventTypes is an Array<CustomEventTypeResponse>
```

Each `CustomEventTypeResponse` has the following structure:

```tsx
{
  // Unique ID for this custom event type
  'id': string;

  // The category this event type belongs to
  'category': string;

  // The subcategory this event type belongs to
  'subcategory': string;

  // List of property names associated with this event type
  'properties': Array<string>;

  // The project this event type belongs to
  'projectId': string;
}
```

Example value:

```tsx
{
  "id": "evt-type-001",
  "category": "donations",
  "subcategory": "completed",
  "properties": ["amount", "currency", "campaignId"],
  "projectId": "42"
}
```

### Get Graph Types for a Custom Event Type

Once you have the ID of a custom event type, you can retrieve any graph visualizations configured for it. These graph types define how the event data should be displayed on a dashboard.

```jsx
const response = await juno.analytics.getCustomGraphTypesById({
  projectName: "my-project",
  eventTypeId: "evt-type-001",
});

// response.graphs is an Array<CustomGraphType>
```

Each `CustomGraphType` has the following structure:

```tsx
{
  // Unique ID for this graph type
  'id': string;

  // The custom event type this graph is associated with
  'eventTypeId': string;

  // The project this graph belongs to
  'projectId': string;

  // Display title for the graph
  'graphTitle': string;

  // The event property to use for the X axis
  'xProperty': string;

  // The event property to use for the Y axis
  'yProperty': string;

  // The type of graph (e.g. "bar", "line")
  'graphType': string;

  // A caption displayed beneath the graph
  'caption': string;
}
```

Example value:

```tsx
{
  "id": "graph-001",
  "eventTypeId": "evt-type-001",
  "projectId": "42",
  "graphTitle": "Donations Over Time",
  "xProperty": "createdAt",
  "yProperty": "amount",
  "graphType": "line",
  "caption": "Total donations completed per day"
}
```

### Step 6: Error Handling

`@ApiUnauthorizedResponse`

→ Make sure your API key has the permission to perform the action.

`@ApiBadRequestResponse`

→ Make sure your input arguments have correct typings and contain all required fields.

→ Make sure `projectName` and `projectId` values reference a project that exists in Juno.

→ Make sure `category` and `subcategory` are non-empty strings when logging or retrieving custom events.

`@ApiNotFoundResponse`

→ Make sure any provided ID or name exists in Juno when retrieving data or associating an object with other objects.

`@ApiInternalServerErrorResponse`

→ A problem occurred on Juno's side. If this happens, please contact support.

For a full list of possible error codes and detailed descriptions, please refer to the [Juno Documentation](https://api-gateway.whitesmoke-cea9a269.eastus.azurecontainerapps.io/docs#/) or contact the infra team for more information.

### Infra Support

If you encounter any issues or need help, you can reach out through the following channels:

- **Slack**: Join the `#gt-infra-support` channel for real-time assistance.

### Conclusion

You are now ready to integrate Juno's Analytics Service into your project! You can log user events, retrieve event history with pagination, and inspect custom event types and graph configurations. For more advanced configurations or questions, refer to the [Juno Documentation](https://api-gateway.whitesmoke-cea9a269.eastus.azurecontainerapps.io/docs#/) or reach out to the infra team for support.