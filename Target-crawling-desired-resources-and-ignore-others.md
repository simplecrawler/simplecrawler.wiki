This is present in a crawler feature that unfortunately I completely forgot to document! I'll try and get to it as soon as I get some time to work on the crawler again. :)

Here's an example of the feature (fetch conditions) in use.

`crawler.addFetchCondition(function(parsedURL) {`
    `if (parsedURL.path.match(/\.(css|jpg|pdf|docx|js|png|ico)/i)) {`
        `console.log("KILLED!",parsedURL.path);`
        `return false;`
    `}`

    `return true;`
`});`
Fundamentally, you give one or a number of functions to the crawler, which it evaluates against every URL it discovers. If even one of those functions returns false, the resource is not fetched.

In this case, if the URL path contains (at any point) a file extension indicating a CSS file, JPEG, PDF, DOCX, etc. - the resource will be abandoned.

Sometimes it's worth fetching plain text documents, even if you're not interested in their contents, since the crawler may use them to discover additional URLs.