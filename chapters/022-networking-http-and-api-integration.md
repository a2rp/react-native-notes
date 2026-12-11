# Chapter 022: Networking, HTTP, and API Integration

## Goals

Send HTTP requests from a React Native app, handle loading and errors, understand response status and JSON parsing, and keep network code separate from screen presentation.

## 1. What is an API?

An API lets an app exchange data with another service. A mobile client might request a list of products, submit a profile update, or ask a server to create an order. HTTP requests include a method, URL, headers, and sometimes a body. The server responds with a status code, headers, and optional content.

Common methods:

- `GET`: request data.
- `POST`: submit data or create a resource.
- `PUT` or `PATCH`: update a resource, depending on the API contract.
- `DELETE`: remove a resource, if the service allows it.

Read the API's documentation. Do not guess its method, data shape, authentication, or pagination rules.

## 2. Make a GET request with `fetch`

React Native provides the standard `fetch` API. A successful network response is not the same as a successful HTTP response: check `response.ok` or the status code before treating the operation as successful.

```tsx
type Product = { id: string; name: string; price: number };

async function fetchProducts(): Promise<Product[]> {
  const response = await fetch('https://api.example.com/products');

  if (!response.ok) {
    throw new Error(`Products request failed with status ${response.status}`);
  }

  const payload: unknown = await response.json();
  if (!Array.isArray(payload)) {
    throw new Error('The server returned an unexpected response.');
  }

  // A real application should validate each item before trusting server data.
  return payload as Product[];
}
```

`response.json()` is asynchronous. TypeScript's type annotation does not validate untrusted JSON at runtime; use a runtime schema or explicit checks for production data.

## 3. Show loading, success, empty, and error states

The screen should explain what is happening. Keep existing data visible during a refresh when that is helpful.

```tsx
function ProductScreen() {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    let ignore = false;

    async function load() {
      try {
        const result = await fetchProducts();
        if (!ignore) setProducts(result);
      } catch {
        if (!ignore) setError('Could not load products. Check your connection and try again.');
      } finally {
        if (!ignore) setLoading(false);
      }
    }

    load();
    return () => { ignore = true; };
  }, []);

  if (loading) return <ActivityIndicator accessibilityLabel="Loading products" />;
  if (error) return <Text>{error}</Text>;
  if (products.length === 0) return <Text>No products are available yet.</Text>;
  return <ProductList products={products} />;
}
```

This example prevents a state update after unmount by ignoring the result. For requests that should actually stop, use cancellation when supported. A full app may use a data-fetching library for caching, retries, and request deduplication.

## 4. Cancel a request when appropriate

`AbortController` can cancel a fetch request when the component is removed or the request is no longer relevant.

```tsx
useEffect(() => {
  const controller = new AbortController();

  async function load() {
    try {
      const response = await fetch(url, { signal: controller.signal });
      if (!response.ok) throw new Error('Request failed');
      setData(await response.json());
    } catch (error) {
      if (!controller.signal.aborted) setError('Could not load data.');
    }
  }

  load();
  return () => controller.abort();
}, [url]);
```

Check runtime and library support for cancellation in the React Native version your app uses. If a request cannot be cancelled, ignore stale results so an older request does not replace newer data.

## 5. Send JSON with POST

To send JSON, set a content type and serialize the body. The server's contract determines the fields and response.

```tsx
async function createNote(title: string, body: string) {
  const response = await fetch('https://api.example.com/notes', {
    method: 'POST',
    headers: {
      Accept: 'application/json',
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ title, body }),
  });

  if (!response.ok) {
    throw new Error(`Could not create note (${response.status})`);
  }

  return response.json();
}
```

Do not assume a `POST` returns JSON; some endpoints return no body. Follow the API specification.

## 6. Handle common failures

- **No connection or DNS failure:** Keep the user's input and show an actionable message.
- **HTTP error such as 401 or 404:** Interpret the status according to the API contract.
- **Server error:** Allow retry when it is safe.
- **Unexpected JSON:** Validate the response before rendering it.
- **Slow request:** Show a loading state and consider a timeout or cancellation strategy.
- **Duplicate submission:** Disable or guard the action while the request is in progress.

Retrying a `GET` is usually safe. Retrying a payment or create request may create duplicates unless the API supports idempotency; understand the server behavior first.

## 7. Organize network code

Keep URL and request logic out of large screen components. A small service module can handle requests and types:

```text
src/
├── services/
│   └── products-api.ts
└── features/products/
    └── ProductScreen.tsx
```

The service returns data or throws a meaningful error. The screen decides how to present loading, error, and success states. This separation makes behavior easier to test.

## 8. Security and configuration

Use HTTPS for production APIs. Never put a private server secret in a mobile app bundle; client code can be inspected. A public base URL is not a secret. Authentication tokens require careful storage and transport, covered in the security chapter.

Do not log passwords, tokens, or private response bodies. Configure environment-specific endpoints using the framework's documented configuration system, and remember that client-side environment values are still visible in the shipped app.

## Exercises

1. Why should code check `response.ok` after `fetch`?
2. Is the type `Product[]` on `response.json()` enough to validate the server's data at runtime?
3. What should the screen do when a request fails after the user typed a form value?
4. Why is it unsafe to include a private server API key in the app bundle?
5. Why can retrying a create request be more dangerous than retrying a GET?

### Exercise answers

1. `fetch` can resolve with an HTTP error response such as 404; checking the status prevents treating it as success.
2. No. TypeScript types are removed at runtime. Validate the response shape before trusting it.
3. Preserve the input, explain the failure, and offer a retry when safe.
4. Anyone who downloads the app can inspect its client code or resources and extract the key.
5. The first request may have succeeded even if the response was lost. Retrying could create a duplicate unless the API supports idempotency.

## Challenge: robust search screen

Build the logic for a search screen that waits until the user submits a query, shows loading, checks the HTTP status, renders results or an empty state, and shows a retry message on failure. Prevent a late response for an old query from replacing the latest results.

### Challenge answer

```tsx
async function searchProducts(query: string, signal: AbortSignal) {
  const url = `https://api.example.com/products?q=${encodeURIComponent(query)}`;
  const response = await fetch(url, { signal });
  if (!response.ok) throw new Error(`Search failed (${response.status})`);
  return response.json();
}

useEffect(() => {
  if (!submittedQuery) return;
  const controller = new AbortController();
  let active = true;

  async function run() {
    setLoading(true);
    setError('');
    try {
      const result = await searchProducts(submittedQuery, controller.signal);
      if (active) setResults(result);
    } catch {
      if (active && !controller.signal.aborted) setError('Search failed. Tap retry to try again.');
    } finally {
      if (active) setLoading(false);
    }
  }

  run();
  return () => { active = false; controller.abort(); };
}, [submittedQuery, retryCount]);
```

Render the results with `FlatList`, and show “No matches” only after a successful response with an empty result. In a real app, validate the JSON before using it and follow the API's pagination and retry rules.

## Key takeaway

Networking is asynchronous and can fail in several ways. Check HTTP status, validate server data, present loading and error states, cancel or ignore stale requests, and keep private secrets on a trusted server.

## References

- [React Native: Networking](https://reactnative.dev/docs/network)
- [MDN: Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [Expo: Environment Variables](https://docs.expo.dev/guides/environment-variables/)
