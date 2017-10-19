To stream native video files on Echo Show, developers must send ``VideoApp.Launch`` directive. Alexa Java SDK provides a corresponding class, ``LaunchDirective``, to help JSON serialization.

Here is an example of using ``LaunchDirecive`` to stream video:

````Java
private SpeechletResponse playVideo() {
    // Create videoApp.play directive
    Metadata metadata = new Metadata();
    metadata.setSubtitle("This is a sample video");
    metadata.setTitle("VideoTitle");
    VideoItem videoItem = new VideoItem();
    videoItem.setMetadata(metadata);
    videoItem.setSource("[video url]");
    LaunchDirective launchDirective = new LaunchDirective();
    launchDirective.setVideoItem(videoItem);

    List<Directive> directives = new ArrayList<>();
    directives.add(launchDirective);

    // Create SpeechletResponse
    SpeechletResponse response = new SpeechletResponse();
    response.setDirectives(directives);
    response.setNullableShouldEndSession(null);
    return response;
}
````

_Additional documentation on VideoApp interface can be found [here][videoapp interface]. You can also check out our [sample skill] that shows how to utilize display interface._

[videoapp interface]: https://developer.amazon.com/docs/custom-skills/videoapp-interface-reference.html
[sample skill]: https://github.com/alexa/skill-samples-java/tree/master/displaytutorial