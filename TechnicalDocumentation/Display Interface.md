With Echo Show, developers can now create skills that interact with customers through both screen and voice. The screen display and selectable elements are created with the use of the ``Template`` and the ``Display`` interface.

## RenderTemplateDirective and Templates

With the Alexa Java SDK, in order for a alexa skill to properly display content on a screen with Alexa, developers must include ``Display.RenderTemplate`` directive in their skill responses. In Alexa Java SDK, the class used to build this directive is named ``RenderTemplateDirective``.

Each ``RenderTemplateDirective`` needs to have a ``Template`` in order to display content on Echo Show. Each template is constructed with a JSON representation and is designed with flexibility in mind so that developers can customize the element size, layout and content of the screen display. Currently, there are two categories of [display templates]:

* ``BodyTemplate`` displays text and images which cannot not be made selectable. Currently has four options

    - ``BodyTemplate1``
    - ``BodyTemplate2``
    - ``BodyTemplate3``
    - ``BodyTemplate6``

* ``ListTemplate`` displays a scrollable list of items, each with associated text and optional images. These images can be made selectable. Currently has two options:
    - ``ListTemplate1``
    - ``ListTemplate2``

Here is an example of a simple Hello World Welcome screen that is built using ``RenderTemplateDirective`` and ``BodyTemplate1``:

````Java
private SpeechletResponse getHelloResponse() {
        String speechText = "Hello world";

        // Create the Simple card content.
        SimpleCard card = new SimpleCard();
        card.setTitle("HelloWorld");
        card.setContent(speechText);

        // Create the plain text output.
        PlainTextOutputSpeech speech = new PlainTextOutputSpeech();
        speech.setText(speechText);

        // Main display body content
        PlainText screenText = new PlainText();
        screenText.setText("This is Hello World Sample Page.");
        BodyTemplate1.TextContent screenTextContent = new BodyTemplate1.TextContent();
        screenTextContent.setPrimaryText(screenText);

        // Include a background image
        ImageInstance imageInstance = new ImageInstance();
        imageInstance.setUrl("[image url]");
        List<ImageInstance> imageSources = new ArrayList<>();
        imageSources.add(imageInstance);
        Image image = new Image();
        image.setSources(imageSources);

        // Build RenderTemplateDirective with BodyTemplate1
        BodyTemplate1 bodyTemplate1 = new BodyTemplate1();
        bodyTemplate1.setToken("HelloWorld");
        bodyTemplate1.setTitle("Hello World!");
        bodyTemplate1.setTextContent(screenTextContent);
        bodyTemplate1.setBackgroundImage(image);
        bodyTemplate1.setBackButtonBehavior(Template.BackButtonBehavior.HIDDEN);
        RenderTemplateDirective renderTemplateDirective = new RenderTemplateDirective();
        renderTemplateDirective.setTemplate(bodyTemplate1);

        List<Directive> directives = new ArrayList<>();
        directives.add(renderTemplateDirective);

        // Create SpeechletResponse
        SpeechletResponse response = new SpeechletResponse();
        response.setOutputSpeech(speech);
        response.setCard(card);
        response.setDirectives(directives);
        response.setNullableShouldEndSession(true);
        return response;
    }
````

The rendered screen will appear as follows:

[[Images/DisplayInterface.png]]

## Handle Display.ElementSelected event

In addition to interacting with the skill by voice, customers can also touch on selectable items on the screen to navigate through a skill. For each selectable element on the screen, the skill developer provides an associated token. This token will be returned in a ``Display.ElementSelected`` request when the associated item is touched. Here is sample JSON for a ``Display.ElementSelected`` request:

````
 "request": {
    "type": "Display.ElementSelected",
    "requestId": "amzn1.echo-api.request.7zzzzzzzzz",
    "timestamp": "2017-06-06T20:05:04Z",
    "locale": "en-US",
    "token": "tokenItem"
  }
````

There is no built-in intent for selecting actions or list items. Alexa Java SDK provides a ``Display`` interface that contains a ``onElementSelected`` method:

````Java
public SpeechletResponse onElementSelected(SpeechletRequestEnvelope<ElementSelectedRequest> requestEnvelope)
````

When the skill receives a ``Display.ElementSelected`` event, the request is routed to ``onElementSelected`` method. Developers needs to implement this interface in their ``Speechlet`` in order to handle such event.

_Additional documentation on the Display interface can be found [here][display interface]. You can also check out our [sample skill] that shows how to utilize Display interface._

[display templates]: https://developer.amazon.com/docs/custom-skills/display-interface-reference.html#types-of-display-templates-for-skills-with-screen-capability
[display interface]: https://developer.amazon.com/docs/custom-skills/display-interface-reference.html
[sample skill]: https://github.com/alexa/skill-samples-java/tree/master/displaytutorial