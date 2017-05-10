### Google text-speech conversion

To get text-speech conversion to work you can use the google speech api. To be allowed to use this service you wil need a authorization key. More information about this and using api’s in c++ can be found on the [api wiki](https://github.com/R2D2-2017/R2D2-2017/wiki/restfull-Api's-in-cpp). When you send the text to the api for conversion, the output will be a audio file. This audio file should be downloaded for playback. 

### Other conversion api's

Google speech api is just one way of getting text converted to speech. Other options are ispeech.org and nexmo.com. There are even more options out there.

### Possible problems

The google speech api seems to return "Daily limit exeeded" every time you make a request to their api. [This](http://stackoverflow.com/questions/20048735/google-translate-api-always-returning-daily-limit-exceeded) post claims this is due to google needing billing information.

A good alternative is [voicerss](http://www.voicerss.org/). That api dus not need any billing information and is free to use (Up to 350 requests a day). It also has been tested and works with the code on the Restfull apis in c++ wiki page. You will still need to use [portaudio and sndfile](https://github.com/R2D2-2017/R2D2-2017/wiki/Playing-audio-files) to play the sound files.

---

If you don't want to depend on having both an internet connection and being allowed to use the above API's, just use [espeak](http://espeak.sourceforge.net/), which is available on most if not all Linux distro's (including RPi) and provides decent quality TTS for both English and Dutch texts, among others.