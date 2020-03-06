# The service API

<!doctype html>
<html>
  <head>
    <title>OneTooX REST Push Service API</title>
    <style type="text/css">
      body {
	font-family: Trebuchet MS, sans-serif;
	font-size: 15px;
	color: #444;
	margin-right: 24px;
}

h1	{
	font-size: 25px;
}
h2	{
	font-size: 20px;
}
h3	{
	font-size: 16px;
	font-weight: bold;
}
hr	{
	height: 1px;
	border: 0;
	color: #ddd;
	background-color: #ddd;
}

.app-desc {
  clear: both;
  margin-left: 20px;
}
.param-name {
  width: 100%;
}
.license-info {
  margin-left: 20px;
}

.license-url {
  margin-left: 20px;
}

.model {
  margin: 0 0 0px 20px;
}

.method {
  margin-left: 20px;
}

.method-notes	{
	margin: 10px 0 20px 0;
	font-size: 90%;
	color: #555;
}

pre {
  padding: 10px;
  margin-bottom: 2px;
}

.http-method {
 text-transform: uppercase;
}

pre.get {
  background-color: #0f6ab4;
}

pre.post {
  background-color: #10a54a;
}

pre.put {
  background-color: #c5862b;
}

pre.delete {
  background-color: #a41e22;
}

.huge	{
	color: #fff;
}

pre.example {
  background-color: #f3f3f3;
  padding: 10px;
  border: 1px solid #ddd;
}

code {
  white-space: pre;
}

.nickname {
  font-weight: bold;
}

.method-path {
  font-size: 1.5em;
  background-color: #0f6ab4;
}

.up {
  float:right;
}

.parameter {
  width: 500px;
}

.param {
  width: 500px;
  padding: 10px 0 0 20px;
  font-weight: bold;
}

.param-desc {
  width: 700px;
  padding: 0 0 0 20px;
  color: #777;
}

.param-type {
  font-style: italic;
}

.param-enum-header {
width: 700px;
padding: 0 0 0 60px;
color: #777;
font-weight: bold;
}

.param-enum {
width: 700px;
padding: 0 0 0 80px;
color: #777;
font-style: italic;
}

.field-label {
  padding: 0;
  margin: 0;
  clear: both;
}

.field-items	{
	padding: 0 0 15px 0;
	margin-bottom: 15px;
}

.return-type {
  clear: both;
  padding-bottom: 10px;
}

.param-header {
  font-weight: bold;
}

.method-tags {
  text-align: right;
}

.method-tag {
  background: none repeat scroll 0% 0% #24A600;
  border-radius: 3px;
  padding: 2px 10px;
  margin: 2px;
  color: #FFF;
  display: inline-block;
  text-decoration: none;
}

    </style>
  </head>
  <body>
  <h1>OneTooX REST Push Service API</h1>
    <div class="app-desc">The OneTooX Archive API allows a customer to receive a copy of the processed job data from OneTooX.</div>
    <div class="app-desc">More information: <a href="https://www.charlietango.dk/">https://www.charlietango.dk/</a></div>
    <div class="app-desc">Contact Info: <a href="onetoox@charlietango.dk">onetoox@charlietango.dk</a></div>
    <div class="app-desc">Version: v1.0</div>
    <div class="app-desc">BasePath:</div>
    <div class="license-info">MIT</div>
    <div class="license-url">https://github.com/OneTooX/RestArchive/blob/master/LICENSE.TXT</div>
  <h2>Access</h2>
    <ol>
      <li>HTTP Basic Authentication</li>
    </ol>

  <h2><a name="__Methods">Methods</a></h2>
  [ Jump to <a href="#__Models">Models</a> ]

  <h3>Table of Contents </h3>
  <div class="method-summary"></div>
  <h4><a href="#Archive">Archive</a></h4>
  <ul>
  <li><a href="#post"><code><span class="http-method">post</span> /api/v1.0/Archive</code></a></li>
  </ul>

  <h1><a name="Archive">Archive</a></h1>
  <div class="method"><a name="post"/>
    <div class="method-path">
    <a class="up" href="#__Methods">Up</a>
    <pre class="post"><code class="huge"><span class="http-method">post</span> /api/v1.0/Archive</code></pre></div>
    <div class="method-summary">Post the archive message. (<span class="nickname">post</span>)</div>
    <div class="method-notes"><p>The Content-Type header must be set and correspond to the content of the body.</p>
<p>Use the Accept header to control the format of the response. Possible values are application/json (default) and application/xml.</p>
<p>If the invocation succeeds HTTP status code 200 is returned.</p>
<p>If the invocation fails a problem details object is returned. The problem details object follows the guidelines in https://tools.ietf.org/html/rfc7807.</p>
<p>The following problem types are explicitly supported by the archive client:</p>
<dl><li><dt>https://onetoox.dk/unknown-receiver</dt><dd>The receiver is not known in the receiving system</dd></li><li><dt>https://onetoox.dk/invalid-archive-category</dt><dd>The archive category is not valid</dd></li><li><dt>https://onetoox.dk/validation-error</dt><dd>Validation error. The specific error is described by the title and detail attributes</dd></li></dl>
</div>


    <h3 class="field-label">Consumes</h3>
    This API call consumes the following media types via the <span class="header">Content-Type</span> request header:
    <ul>
      <li><code>application/json</code></li>
      <li><code>text/json</code></li>
      <li><code>application/*+json</code></li>
      <li><code>application/xml</code></li>
      <li><code>text/xml</code></li>
      <li><code>application/*+xml</code></li>
    </ul>

    <h3 class="field-label">Request body</h3>
    <div class="field-items">
      <div class="param">ArchiveMessage <a href="#ArchiveMessage">ArchiveMessage</a> (required)</div>

      <div class="param-desc"><span class="param-type">Body Parameter</span> &mdash;  </div>

    </div>  <!-- field-items -->




    <h3 class="field-label">Return type</h3>
    <div class="return-type">
      
      String
    </div>

    <!--Todo: process Response Object and its headers, schema, examples -->


    <h3 class="field-label">Produces</h3>
    This API call produces the following media types according to the <span class="header">Accept</span> request header;
    the media type will be conveyed by the <span class="header">Content-Type</span> response header.
    <ul>
      <li><code>text/plain</code></li>
      <li><code>application/json</code></li>
      <li><code>text/json</code></li>
      <li><code>application/xml</code></li>
      <li><code>text/xml</code></li>
    </ul>

    <h3 class="field-label">Responses</h3>
    <h4 class="field-label">200</h4>
    Success
        <a href="#String">String</a>
    <h4 class="field-label">400</h4>
    Bad Request
        <a href="#ProblemDetails">ProblemDetails</a>
  </div> <!-- method -->
  <hr/>

  <h2><a name="__Models">Models</a></h2>
  [ Jump to <a href="#__Methods">Methods</a> ]

  <h3>Table of Contents</h3>
  <ol>
    <li><a href="#ArchiveMessage"><code>ArchiveMessage</code> - </a></li>
    <li><a href="#AttentionInfo"><code>AttentionInfo</code> - </a></li>
    <li><a href="#Channel"><code>Channel</code> - </a></li>
    <li><a href="#ChannelResolution"><code>ChannelResolution</code> - </a></li>
    <li><a href="#Document"><code>Document</code> - </a></li>
    <li><a href="#JobStatus"><code>JobStatus</code> - </a></li>
    <li><a href="#MailPriority"><code>MailPriority</code> - </a></li>
    <li><a href="#ProblemDetails"><code>ProblemDetails</code> - </a></li>
    <li><a href="#ReceiverType"><code>ReceiverType</code> - </a></li>
  </ol>

  <div class="model">
    <h3><a name="ArchiveMessage"><code>ArchiveMessage</code> - </a> <a class="up" href="#__Models">Up</a></h3>
    <div class='model-description'>The message containing the job metadata, document and addendums.</div>
    <div class="field-items">
      <div class="param">jobId </div><div class="param-desc"><span class="param-type"><a href="#integer">Integer</a></span> The ID of the delivery job. format: int32</div>
<div class="param">parentJobId </div><div class="param-desc"><span class="param-type"><a href="#integer">Integer</a></span> The ID of the parent job, if any. Used for mail merges. The value is 0 if there is no parent. format: int32</div>
<div class="param">createTime </div><div class="param-desc"><span class="param-type"><a href="#DateTime">Date</a></span> The time of creation of the job. format: date-time</div>
<div class="param">customerId </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The ID of the customer that the user belongs to. </div>
<div class="param">division </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The name of the division that the user belongs to. </div>
<div class="param">userId </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The ID of the user that sent the job. </div>
<div class="param">mainDocument </div><div class="param-desc"><span class="param-type"><a href="#Document">Document</a></span> The main document. </div>
<div class="param">addendums (optional)</div><div class="param-desc"><span class="param-type"><a href="#Document">array[Document]</a></span> The list of addendums, if any. </div>
<div class="param">fixedAddendumName (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The name of the fixed addendum, if any. </div>
<div class="param">archiveCaseId (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The case ID used for archiving, if any. </div>
<div class="param">archiveCategory </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The category for archiving. </div>
<div class="param">archiveDescription (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The description for archiving, if any. </div>
<div class="param">status </div><div class="param-desc"><span class="param-type"><a href="#JobStatus">JobStatus</a></span> The status of the job. </div>
<div class="param">channel </div><div class="param-desc"><span class="param-type"><a href="#Channel">Channel</a></span> The main channel of the job. </div>
<div class="param">channelResolution </div><div class="param-desc"><span class="param-type"><a href="#ChannelResolution">ChannelResolution</a></span> The resolution of the main channel of the job. </div>
<div class="param">clientAddress </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The IP address of the client delivering the job. </div>
<div class="param">clientInfo </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> Information on the client delivering the job. For non-webservice delivery this is the user agent of the client browser. </div>
<div class="param">clientVersion </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The version of the client. For webservice delivery this is the version of the OneTooX server. </div>
<div class="param">isColorPrint (optional)</div><div class="param-desc"><span class="param-type"><a href="#boolean">Boolean</a></span> Determines if color was used for remote printing. </div>
<div class="param">receiver </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The ID of the receiver, e.g. a civil registration no. or a CBR no. </div>
<div class="param">receiverType </div><div class="param-desc"><span class="param-type"><a href="#ReceiverType">ReceiverType</a></span> The type of the receiver. </div>
<div class="param">attentionInfo (optional)</div><div class="param-desc"><span class="param-type"><a href="#AttentionInfo">AttentionInfo</a></span> The AttentionInfo, if any. </div>
<div class="param">customerText (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The customer-specified text, if any. </div>
<div class="param">digitalDestinationCountry (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> ISO code of the destination country for digital delivery. Currently only DK is supported. </div>
<div class="param">digitalPostReceipt (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The receipt from Digital Post, if this is the main channel. </div>
<div class="param">documentType </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The document type used for creating the job. </div>
<div class="param">digitalPostResponse (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The Digital Post response address that the receiver can reply to if supplied. </div>
<div class="param">digitalPostResponseSubject (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The subject belonging to the Digital Post response address. </div>
<div class="param">materialId (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The Digital Post material ID, if Digital Post is the main channel. </div>
<div class="param">title </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The title of the job. </div>
<div class="param">isArchived (optional)</div><div class="param-desc"><span class="param-type"><a href="#boolean">Boolean</a></span> Determines if the job is archived. </div>
<div class="param">isDuplex (optional)</div><div class="param-desc"><span class="param-type"><a href="#boolean">Boolean</a></span> Determines if the document is printed in duplex, if sent to remote print or local print. </div>
<div class="param">mailPriority (optional)</div><div class="param-desc"><span class="param-type"><a href="#MailPriority">MailPriority</a></span> The mail priority, if sent to remote print. </div>
<div class="param">totalNumberOfPages </div><div class="param-desc"><span class="param-type"><a href="#integer">Integer</a></span> The total number of pages in the main document and addendums. format: int32</div>
<div class="param">totalNumberOfSheets </div><div class="param-desc"><span class="param-type"><a href="#integer">Integer</a></span> The total number of sheets in the main document and addendums. format: int32</div>
<div class="param">totalSize </div><div class="param-desc"><span class="param-type"><a href="#integer">Integer</a></span> The total size in bytes of the main document and addendums. format: int32</div>
<div class="param">outputSystem </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The output system that was used to deliver the delivery. </div>
<div class="param">postalDestinationCountry (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> ISO code of the destination country for postal delivery. </div>
<div class="param">sendingSystem </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The name of the system that sent the document </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3><a name="AttentionInfo"><code>AttentionInfo</code> - </a> <a class="up" href="#__Models">Up</a></h3>
    <div class='model-description'>AttentionInfo contains data related to the Digital Post AttentionFormat - see https://digst.dk/media/16810/vejledning-i-anvendelse-af-attentionformatet.pdf.</div>
    <div class="field-items">
      <div class="param">pNummer (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The P-nummer of the receiver. </div>
<div class="param">email (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The e-mail of the receiver. </div>
<div class="param">personNavn (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The name of the receiver. </div>
<div class="param">enhedsNavn (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The OU of the receiver. </div>
<div class="param">primaerKlasse (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> FORM code (public classification). </div>
<div class="param">sekundaerKlasse (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> KLE code or similar (public classification). </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3><a name="Channel"><code>Channel</code> - </a> <a class="up" href="#__Models">Up</a></h3>
    <div class='model-description'><p>The main channel of the job.</p>
<table><tr><td>1</td><td>e-Boks.</td></tr><tr><td>2</td><td>Remote print.</td></tr><tr><td>3</td><td>Addendum.</td></tr><tr><td>5</td><td>Digital Post.</td></tr><tr><td>7</td><td>Local Print.</td></tr><tr><td>8</td><td>Archive.</td></tr><tr><td>9</td><td>Email.</td></tr><tr><td>10</td><td>e-Boks Ekspres.</td></tr></table>
</div>
    <div class="field-items">
          </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3><a name="ChannelResolution"><code>ChannelResolution</code> - </a> <a class="up" href="#__Models">Up</a></h3>
    <div class='model-description'><p>The delivery resolution of the channel. The value is Accepted if delivery is mandatory.</p>
<table><tr><td>0</td><td>Accepted.</td></tr><tr><td>1</td><td>Not delivered due to no receiver.</td></tr><tr><td>2</td><td>Not delivered due to invalid receiver format.</td></tr><tr><td>3</td><td>Not delivered due to receiver not being registered in the receiving system.</td></tr></table>
</div>
    <div class="field-items">
          </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3><a name="Document"><code>Document</code> - </a> <a class="up" href="#__Models">Up</a></h3>
    <div class='model-description'>A Document represents the main document of a job or an addendum.</div>
    <div class="field-items">
      <div class="param">contentType </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The content type of the document. Currently only application/pdf is supported. </div>
<div class="param">documentData </div><div class="param-desc"><span class="param-type"><a href="#ByteArray">byte[]</a></span> The contents of the document. format: byte</div>
<div class="param">title </div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> The title of the document. </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3><a name="JobStatus"><code>JobStatus</code> - </a> <a class="up" href="#__Models">Up</a></h3>
    <div class='model-description'><p>The status of the job.</p>
<table><tr><td>0</td><td>Waiting to get delivered to one or more channels.</td></tr><tr><td>1</td><td>Delivered to all channels.</td></tr><tr><td>3</td><td>The job has been cancelled and will not be delivered.</td></tr><tr><td>99</td><td>A fatal error has occurred and the job will not be delivered.</td></tr><tr><td>11</td><td>Delivery was not possible and this was acceptable for the channel.</td></tr></table>
</div>
    <div class="field-items">
          </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3><a name="MailPriority"><code>MailPriority</code> - </a> <a class="up" href="#__Models">Up</a></h3>
    <div class='model-description'><p>The mail priority of the job.</p>
<table><tr><td>1</td><td>Priority.</td></tr><tr><td>2</td><td>Economy.</td></tr></table>
</div>
    <div class="field-items">
          </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3><a name="ProblemDetails"><code>ProblemDetails</code> - </a> <a class="up" href="#__Models">Up</a></h3>
    <div class='model-description'></div>
    <div class="field-items">
      <div class="param">type (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">title (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">status (optional)</div><div class="param-desc"><span class="param-type"><a href="#integer">Integer</a></span>  format: int32</div>
<div class="param">detail (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">instance (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3><a name="ReceiverType"><code>ReceiverType</code> - </a> <a class="up" href="#__Models">Up</a></h3>
    <div class='model-description'><p>The type of receiver of the job.</p>
<table><tr><td>0</td><td>No receiver.</td></tr><tr><td>1</td><td>Person.</td></tr><tr><td>2</td><td>Company.</td></tr><tr><td>3</td><td>Email.</td></tr></table>
</div>
    <div class="field-items">
          </div>  <!-- field-items -->
  </div>
  </body>
</html>
