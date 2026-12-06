# API Client (Postman-like, runs in the browser)

A simple single-file tool for testing APIs. Send HTTP requests and see the status and response data. No installation, no server.

## Getting started

1. Open `api-client.html` in your browser (double-click the file).
2. That's it. The app itself needs no install or internet connection (only the API you call does).

## Features

- **GET**, **POST**, **PUT** and **DELETE** methods
- **URL** input (press `Enter` to send)
- **JSON body** with validation before sending and a "Format JSON" button
- **Headers**: add and remove as needed (default: `Content-Type: application/json`)
- Displays **status**, response time, response size and **response data** (JSON is pretty-printed)
- **Save requests** to the browser's `localStorage`
- **Clear form** and **clear body** buttons

## Usage

1. Choose a method and enter the URL.
2. Add headers if needed (for example `Authorization`).
3. For POST and PUT, write the body as JSON. GET requests send no body.
4. Click **Send** and read the result.

### Example

- Method: `POST`
- URL: `https://jsonplaceholder.typicode.com/posts`
- Body:

```json
{
  "title": "hello",
  "body": "test",
  "userId": 1
}
```

## Saving and loading requests

- Optionally enter a request name and click **Save**. The method, URL, headers and body are stored.
- If you give no name, the request is named `METHOD url`.
- Saving under an existing name updates that entry instead of creating a duplicate.
- Click any item under "Saved requests" to fill the form with its values. Click ✕ to delete it.
- When you refresh or reopen the page, the last saved or loaded request is restored automatically.

## Clearing

- **Clear form** resets the method, URL, name, headers and body to their defaults, and resets the response area.
- **Clear body** empties only the body.
- Neither action deletes saved requests.

## Limitations and notes

- **CORS:** because the app runs in the browser, requests are blocked if the server does not send an `Access-Control-Allow-Origin` header, and you will see an error. This is a browser restriction that Postman does not have. For your own API, enable CORS on the server.
- **localStorage:** data is stored only in that browser and at that file location. It is not visible in private/incognito mode or in another browser.
- **Security:** if you save tokens or passwords (such as an `Authorization` header), they remain as plain text in the browser. Avoid saving sensitive data on a shared computer.
- `PATCH`, separate query-parameter fields and response headers are not supported yet.

## Files

| File | Description |
|---|---|
| `api-client.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `README.md` | This guide |
