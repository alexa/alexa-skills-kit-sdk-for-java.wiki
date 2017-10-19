The ``PlaybackController`` interface enables skills to handles requests sent when a customer interacts with player controls such as buttons on a device or a remote control. Those requests are different from normal voice requests such as "Alexa, next song" which are standard intent requests. In order to enable skill to handle PlaybackController requests, developers must implement ``PlaybackController`` interface from Alexa Java SDK  in their ``Speechlet`` class.

Methods that developer need to provide implementation on are as follows:

* ``SpeechletResponse onNextCommandIssued(SpeechletRequestEnvelope<NextCommandIssuedRequest> requestEnvelope);``
* ``SpeechletResponse onPauseCommandIssued(SpeechletRequestEnvelope<PauseCommandIssuedRequest> requestEnvelope);``
* ``SpeechletResponse onPlayCommandIssued(SpeechletRequestEnvelope<PlayCommandIssuedRequest> requestEnvelope);``
* ``SpeechletResponse onPreviousCommandIssued(SpeechletRequestEnvelope<PreviousCommandIssuedRequest> requestEnvelope);``

_Additional documentation about PlaybackController interface can be found [here][playbackcontroller interface]._

[playbackcontroller interface]: https://developer.amazon.com/docs/custom-skills/playback-controller-interface-reference.html