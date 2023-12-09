Here is a list of potential streamer-oriented features we are thinking of implementing to make this tool used by more people.
We probably won't implement everything in this list (or in a very long time),
so if you are a streamer please tell us what you want the most in our discord
This will help us know what we should work on in priority

<details>
  <summary>### Support other Voice Recognition services</summary>
We are currently using the Web Speech API to have free speech recognition.<br>
Other alternatives could be supported to maybe allow:

- Voice capture when OBS is running without requiring a web browser tab constantly open
- Automatic language detection (Microsoft Azure API allows this but is not free)
- More control over things like punctuation or automatic censoring
</details>
<details>
  <summary>Cheaper translation using Azure API</summary>
Microsoft Azure Translation API is 50% cheaper than Google API with comparable results
</details>
<details>
  <summary>Look into open source translation models</summary>
Some open source models may allow free translations generated directly on your computer.<br>
This process will probably be CPU heavy, with only a limited set of language supported.
</details>
<details>
  <summary>Simpler ways to pay for translation</summary>
Let streamers enable translation without worrying about API keys<br>
(By paying us directly to enable translation, or letting viewers pay with bits)<br>
This may allow streamers to pay less because of quantity discounts
</details>
<details>
  <summary>Send captions text to OBS</summary>
Connect to OBS (probably using obs-websocket) to integrate captions directly into the stream, this would make them available in VODs, but only in one language (Probably spoken one).<br>
This captions "track" will also probably be supported on most streaming services.
</details>
<details>
  <summary>Captions browser source</summary>
Integrate your captions directly in your OBS scenes via a browser source.<br>
Captions would be visible on any streaming platforms, and anywhere VODs are uploaded next, but viewers wouldn't be able to hide them or choose language/style/position
</details>
<details>
  <summary>Banned words</summary>
Allow censoring words so they don't appear in captions (on top of the current automatic censoring out of our control)
</details>
<details>
  <summary>Export generated captions</summary>
Save captions transcript as SRT files. This would allow you to combine them later to VODs
</details>