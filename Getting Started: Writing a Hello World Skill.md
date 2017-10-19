_Note: Before creating your own HelloWorld skill, you must [[set up Alexa Java SDK as a dev dependency|Setup Guide]]._

This page describes a detailed instruction on how to write a HelloWorld skill using Alexa Java SDK.

The source code for a sample HelloWorld skill can be found [here][HelloWorld].

1. <a href="#structure">Basic project structure</a>
2. <a href="#event">Create event handlers</a>
3. <a href="#response">Build a Hello World response</a>

## <a name="structure">Basic project structure</a>
Your HelloWorld skill needs to implement the following two classes:

1. ``HelloWorldSpeechlet`` which implements ``Speechlet``
2. ``HelloWorldSpeechletRequestStreamHandler`` which extends ``SpeechletRequestStreamHandler``

### HelloWorldSpeechlet
A ``Speechlet`` is a speech-enabled web service that runs in the cloud.

``HelloWorldSpeechlet`` is where you create event handlers that receive and respond to speech-initiated requests. For HelloWorld skill, there are four types of requests you need to handle gracefully in the skill:

* SessionStartedRequest
* LaunchRequest
* IntentRequest
* SessionEndedRequest

These four request types are the most common ones that almost every skill will receive. As the complexity of the skill increases, a skill speechlet may also need to handle other request types.

### HelloWorldSpeechletRequestStreamHandler

``SpeechletRequestStreamHandler`` is required when hosting the service as an AWS Lambda function. It functions as the primary entry point when executing your Lambda function.

``HelloWorldSpeechletRequestStreamHandler`` extends ``SpeechletRequestStreamHandler`` in order to register ``HelloWorldSpeechlet`` with the handler and to specify which Alexa application is supported via supply the application ID to the handler. See example below:

```Java
public final class HelloWorldSpeechletRequestStreamHandler extends SpeechletRequestStreamHandler {
      private static final Set<String> supportedApplicationIds = new HashSet<String>();

      static {
          supportedApplicationIds.add("[unique-value-here]");
      }

      public HelloWorldSpeechletRequestStreamHandler() {
          super(new HelloWorldSpeechlet(), supportedApplicationIds);
      }
  }
```

## <a name="event">Create event handlers</a>

For each different type of request, skill speechlet must provide a unique event handler method to handle or gracefully fail the request by providing proper response message.

``HelloWorldSpeechlet`` needs to provide implementations for the four following methods:

* ``public void onSessionStarted(final SessionStartedRequest request, final Session session) throws SpeechletException``
* ``public SpeechletResponse onLaunch(final LaunchRequest request, final Session session) throws SpeechletException``
* ``public SpeechletResponse onIntent(final IntentRequest request, final Session session) throws SpeechletException``
* ``public void onSessionEnded(final SessionEndedRequest request, final Session session) throws SpeechletException``

``onSessionStarted`` and ``onSessionEnded`` do not have any implementation and can be left empty here since they do not require ``SpeechletResponse`` as a return value. Many more complicated skills initialize backend logic during these requests.

``onLaunch`` is where the skill usually prompts the customer with a welcome message, as shown in the following example:

```java
@Override
    public SpeechletResponse onLaunch(final LaunchRequest request, final Session session)
            throws SpeechletException {
        return getWelcomeResponse();
    }
```

The getWelcomeResponse() method will have implementation to construct a ``SpeechletResponse`` object. See <a href="#response">below</a>

``onIntent`` is where the skill handles requests from all intents defined in the [interaction model]. Different intent requests can be distinguished by using the intent name. For example, if ``HelloWorldIntent`` is defined in the interaction model, it can be fetched in the following way:

```java
@Override
    public SpeechletResponse onIntent(final IntentRequest request, final Session session)
            throws SpeechletException {
        Intent intent = request.getIntent();
        String intentName = (intent != null) ? intent.getName() : null;

        if ("HelloWorldIntent".equals(intentName)) {
            return getHelloResponse();
        } else {
            throw new SpeechletException("Invalid Intent");
        }
    }
```

## <a name="response">Build a Hello World response</a>

A ``SpeechletResponse`` may contain the following attributes:
* ``OutputSpeech``
* ``Reprompt``
* ``Card``
* List of ``Directive``
* ``shouldEndSession``

You can individually set each attribute to construct the response object. Alternatively, the Alexa Java SDK conveniently provides the following two methods to quickly build basic responses:
* ``newAskResponse(final OutputSpeech outputSpeech,final Reprompt reprompt)``
* ``newTellResponse(final OutputSpeech outputSpeech, final Card card)``

#### Example 1: Ask Response
```java
private SpeechletResponse getWelcomeResponse() {
        String speechText = "Welcome to the Alexa Skills Kit, you can say hello";

        // Create the Simple card content.
        SimpleCard card = new SimpleCard();
        card.setTitle("HelloWorld");
        card.setContent(speechText);

        // Create the plain text output.
        PlainTextOutputSpeech speech = new PlainTextOutputSpeech();
        speech.setText(speechText);

        // Create reprompt
        Reprompt reprompt = new Reprompt();
        reprompt.setOutputSpeech(speech);

        return SpeechletResponse.newAskResponse(speech, reprompt, card);
    }
```

#### Example 2: Tell Response
```
private SpeechletResponse getHelloResponse() {
         String speechText = "Hello world";

         // Create the Simple card content.
         SimpleCard card = new SimpleCard();
         card.setTitle("HelloWorld");
         card.setContent(speechText);

         // Create the plain text output.
         PlainTextOutputSpeech speech = new PlainTextOutputSpeech();
         speech.setText(speechText);

         return SpeechletResponse.newTellResponse(speech, card);
     }
```

_Next Step: [[More sample apps|Sample Apps]]_


[interaction model]: https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/defining-the-voice-interface
[HelloWorld]: https://github.com/alexa/skill-samples-java/tree/master/helloworld
