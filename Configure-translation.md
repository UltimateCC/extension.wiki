As a streamer, you can enable translation on your channel using the Google Translation API.

This requires you to create a Google Cloud account and get an API key

- Create a Google Cloud account https://cloud.google.com/
- Enable the Cloud Translation API on your projet https://console.cloud.google.com/apis/library/translate.googleapis.com
- In the left menu, go to APIs & Services -> Credentials
- Create credentials -> API key
- To mitigate risks if you API key leaks: Edit API key and:
  - Restrict it to our server IP adress: `37.187.180.246`
  - Restrict it to Cloud Translation API
- Copy your API key and save it in the dashboard

If you encounter error "403: Forbidden" when saving your key :
- Check again if [Cloud translation API](https://console.cloud.google.com/apis/library/translate.googleapis.com) is enabled
- Check again your API key restrictions

Then you can add any language you want to be translated !

Free trial credits will allow you to ensure everything is working fine, and estimating your costs before actually paying.

Note: When saving your key, we try a 2 character long request to the API to ensure your key is valid

Expect a cost around 0.70$/hour/language ( highly variable depending how much you speak )





