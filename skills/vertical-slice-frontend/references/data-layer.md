# Data layer

Examples are TypeScript with axios and use a made-up `Task` resource. Match the project's HTTP library and API shapes.

## Contract

`shared/contract/request` holds outbound types, `shared/contract/response` inbound ones. They mirror the API exactly, names included. If the project can generate them from an OpenAPI spec, do that instead of writing them by hand.

```ts
// shared/contract/response/task-response.ts
export type TaskResponse = { id: number; title: string; done: boolean };

// shared/contract/request/create-task-request.ts
export type CreateTaskRequest = { title: string };
```

## HTTP client and errors

The token interceptor, the 401 handling and the session event apply only to apps with sign-in. Without it, keep the client and the error mapping.

One client instance, in `shared/lib`. It is the only place that knows about auth headers and the API's error format, so everything above it deals with a single error type.

```ts
// shared/lib/http-client.ts
export const AUTH_SESSION_CLEARED_EVENT = "app:auth-session-cleared";

export class ApiError extends Error {
  constructor(
    message: string,
    readonly status?: number,
    readonly errors?: Record<string, string[]>,
  ) {
    super(message);
    this.name = "ApiError";
  }
}

export const apiClient = axios.create({ baseURL: API_BASE_URL }); // from env

apiClient.interceptors.request.use((config) => {
  const token = getAccessToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      clearAccessToken();
      if (typeof window !== "undefined") {
        window.dispatchEvent(new Event(AUTH_SESSION_CLEARED_EVENT));
      }
    }
    return Promise.reject(toApiError(error));
  },
);
```

`toApiError` picks the most specific message available: first validation message, then the body's detail, then its title, then the status, then the network error. For APIs that return RFC 7807 problem details, those are `errors`, `detail` and `title`. Also export `isApiError` and `getApiErrorMessage(error, fallback)` for the UI.

Services, hooks and providers let errors propagate. The UI decides what to show.

## Services

Plain async functions, one per API call. No React, no caching. They translate arguments into a request and return contract types.

```ts
// shared/services/task-service.ts
export const TASK_PAGE_SIZE = 20;

export class TaskNotFoundError extends Error {}

export async function fetchTask(id: number): Promise<TaskResponse> {
  try {
    const { data } = await apiClient.get<TaskResponse>(`/tasks/${id}`);
    return data;
  } catch (error) {
    if (error instanceof ApiError && error.status === 404) {
      throw new TaskNotFoundError(`Task ${id} was not found`);
    }
    throw error;
  }
}

export async function createTask(request: CreateTaskRequest): Promise<TaskResponse> {
  const { data } = await apiClient.post<TaskResponse>("/tasks", request);
  return data;
}
```

A domain error such as `TaskNotFoundError` is worth adding when the UI reacts differently to that case.

Record API quirks (required bodies, fields that are rejected, version differences) as a comment on the service function, where the next person will look.

## Hooks

One `use-*.ts` per concern, holding the query key and the hook. See [nextjs-react-query.md](nextjs-react-query.md) for TanStack Query code.

A hook that two features need lives in `shared/queries`. So does a key that one feature reads and another invalidates.

## Session

A provider in `shared/providers` owns the signed-in user:

- on mount, if a token exists, fetch the current user; clear the token if that fails;
- listen for the session-cleared event and reset the user, so an expired token signs the user out from anywhere;
- expose `user`, `isLoading`, `login`, `logout` through a `useAuth` hook that throws outside the provider.

Keeping the token in `localStorage` is simple but readable by any injected script. Prefer an httpOnly cookie when the API supports it, and keep token access behind `shared/lib` so the choice can change.
