*Help, I've moved a message out of the spam folder to learn it as not spam, and when I get a message from the same sender it's still marked as spam?*

What you probably want to do is to whitelist the sender in the Webmail -> Settings -> Spam configuration.

There are many spam checks. The learning of spam affects the Bayes probability engine which looks at the mail and by using probability calculations gives the message a probability score. By learning as spam, similar messages will get a higher score. By learning as not spam, similar messages will get a lower score, or a negative score. But with all the learning in the world there's no way to ensure that the email would never be classified as spam.

if you look at the mail header, there will be a line like:

    X-Spam-Status:  Yes, score=5.7 required=5.0 tests=HTML_IMAGE_ONLY_08,  
    HTML_IMAGE_RATIO_02,HTML_MESSAGE,HTML_SHORT_LINK_IMG_1,MIME_HTML_ONLY autolearn=no version=3.2.5

In the `tests=` section it lists all the stuff that has triggered this particular message as spam. Your bank email is triggering a few of these. There's no test that alone will trigger an email as spam, there's always a few that has to be triggered. What you probably will see is that the bayes learning will lower the score, but not by that much. In this case the score was 5.7 and we could probably learn this message down below 5. But if the message has a score of 8-10, even if you would learn 100 identical emails as not spam, it would not get the score down below 5. In that case we would have to whitelist the sender to make sure that the email is not classified as spam.
