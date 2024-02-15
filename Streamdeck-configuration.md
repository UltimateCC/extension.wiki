Ultimate Closed Captions automation is possible using HTTP requests. This allows quick actions on the dashboard from an external source (like a streamdeck)

## Quick language switch from streamdeck

If you are often speaking different languages during your streams, you can configure your streamdeck to change your spoken language by simply pushing a button:

- Go to your dashboard in HTTP tab and copy your base url
- Append `?setlang=en-US` to the copied url (replace language code with any other one)
  - [Check here for a list of language codes](https://github.com/Sytorex-pro/UltimateClosedCaptions/blob/739ab1f80795e67538c3f4087a3b36f4f01cd81d/website/src/components/MicrophoneApp/speechLanguages.ts)
  - Omitting the language code will allow you to switch between your two most recent spoken languages
- To check if the url is working, try pasting it in a new tab of your browser, and check the result on your dashboard
- Configure your streamdeck to run a HTTP GET request in the background when you push a button
  - With an Elgato streamdeck, this can be done with a System/Website action, and by checking "GET request in background"

If you speak multiple languages, don't forget to add both of your spoken languages to translation target languages.
Your actual spoken language will be automatically excluded from translation.

## Supported actions
Other actions can be triggered by HTTP requests.

All of these will only work if your dashboard is open.

This URL format may change in the future.

| Action        | Description |
| ------------- | ----------- |
| ?setlang=en-US| Change the current spoken language |
| ?stop=        | Stop listening |
| ?start=       | Start listening |




