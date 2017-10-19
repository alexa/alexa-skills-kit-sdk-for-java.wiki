## AudioPlayer Directives
Developers can include the following directives in their skill responses (respectively)
* ``PlayDirective``
* ``StopDirective``
* ``ClearQueueDirective``

Here is an example of using ``PlayDirective`` to stream audio:

````Java
private SpeechletResponse playAudio() {
    String speechText = "Preparing to play audio.";

    // Create the plain text output.
    PlainTextOutputSpeech speech = new PlainTextOutputSpeech();
    speech.setText(speechText);

    Stream stream = new Stream();
    stream.setOffsetInMilliseconds(0);
    stream.setToken("string");
    stream.setUrl("[audio url]");
    AudioItem audioItem = new AudioItem();
    audioItem.setStream(stream);
    PlayDirective playDirective = new PlayDirective();
    playDirective.setAudioItem(audioItem);
    playDirective.setPlayBehavior(PlayBehavior.REPLACE_ALL);

    List<Directive> directives = new ArrayList<>();
    directives.add(playDirective);

    SpeechletResponse response = new SpeechletResponse();
    response.setOutputSpeech(speech);
    response.setDirectives(directives);
    response.setNullableShouldEndSession(true);

    return response;
}
````

In the above example, Alexa will speak the text first and then try to play audio. Note that session should be set to end (``shouldEndSession = true``) when trying to play audio stream. Otherwise, the skill will try to play the audio and then immediately pause it to wait for the customer's voice command.

## AudioPlayer Requests

During audio playback, Alexa sends the following requests to the skill to notify the change of playback state:

* AudioPlayer.PlaybackStarted
* AudioPlayer.PlaybackFinished
* AudioPlayer.PlaybackStopped
* AudioPlayer.PlaybackNearlyFinished
* AudioPlayer.PlaybackFailed

Alexa Java SDK provides a ``AudioPlayer`` interface which contains five abstract methods used to handle the five requests above:

* ``SpeechletResponse onPlaybackStarted(SpeechletRequestEnvelope<PlaybackStartedRequest> requestEnvelope)``
* ``SpeechletResponse onPlaybackFinished(SpeechletRequestEnvelope<PlaybackFinishedRequest> requestEnvelope)``
* ``SpeechletResponse onPlaybackStopped(SpeechletRequestEnvelope<PlaybackStoppedRequest> requestEnvelope);``
* ``SpeechletResponse onPlaybackNearlyFinished(SpeechletRequestEnvelope<PlaybackNearlyFinishedRequest> requestEnvelope);``
* ``SpeechletResponse onPlaybackFailed(SpeechletRequestEnvelope<PlaybackFailedRequest> requestEnvelope)``

Alexa Java SDK will route AudioPlayer requests to their corresponding handling method. Developers needs to implement this interface in their ``Speechlet`` in order to handle such event.

_Additional documentation on AudioPlayer interface can be found [here][audioplayer interface]._

[audioplayer interface]: https://developer.amazon.com/docs/custom-skills/audioplayer-interface-reference.html