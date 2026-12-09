# Your First Request in Postman

This page walks you through sending your first request to the
OpenWeather API with Postman. You need your API key and a Postman
account. See [Prerequisites](prerequisites.md) if you do not have
them yet.

## Send the Request

1. Open Postman in your browser or the desktop app and sign in.
2. Create a new HTTP request.
3. Make sure the method next to the address field is set to **GET**.
4. Paste this line into the address field:

    ```
    https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric
    ```

5. Replace `YOUR_API_KEY` with your own key. Check that no spaces
   came with it when you pasted.
6. Click **Send**.

## Read the Result

Postman shows two things below the request:

- **The status code.** `200 OK` means the request worked. Any other
  code means something went wrong. See [Error Handling](errors.md).
- **The response body.** This is the weather data in JSON format.
  See [Reading the Response](response.md) for what each field means.

!!! tip
    Postman shows each part of the address in its **Params** tab.
    You can change the city there, for example from `London` to
    `Prague`, and click **Send** again.

!!! warning
    A `401` status straight after creating your key usually means the
    key is not active yet. New keys take up to **2 hours** to activate.
