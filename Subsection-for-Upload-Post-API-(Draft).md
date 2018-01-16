h3. Upload/Post API (Streaming)

The interface of streaming resource is similar to the "asynchronous resources":/wiki/Rest.li-User-Guide#asynchronous-resources with a callback parameter that's used to return the result.

```java
@Override
public void create(Publisher<ByteString> publisher, Callback<CreateResponse> callback) {
  Subscriber<ByteString> subscriber = MySubscriber(callback);
  publisher.subscribe(subscriber);
}
```

*Create Response*

The standard _CreateResponse_ represents the response of the uploading.

*Reading Unstructured Data*

Streaming requires the data to be read/write in continuous chunks manner. Simple bytes array or InputStream won't do the job. Rest.li adopt the "Reactive Streaming":http://reactive-streams.org standard and the "Flow":https://community.oracle.com/docs/DOC-1006738 interfaces introduced in Java 9. Refer to their documentation for more details.

ByteString is essentially Rest.li's immutable bytes array implementation and is used here to represent a single _chunk_. "Subscriber":https://docs.oracle.com/javase/9/docs/api/java/util/concurrent/Flow.Subscriber.html requests for chunks when the resource is ready to consume data. Asynchronously, a number of chunks (determined by the data Publisher) will be received by this subscriber at a later time.

*Writing Unstructured Data w. R2 Writer*

Rest.li's R2 layer has its own Reactive Streaming implementation that is somewhat similar to Java 9's Flow. If a writer is already provided, it can be easily converted to Publisher using the provided FlowBridge util. 

```java
Writer dataWriter = new ResumeDataWriter(id);
Publisher<ByteString> dataPublisher = FlowBridge.toPublisher(dataWriter);
```

*Setting the Content-Type*

A content-specific "MIME content-type":https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types is required for the unstructured response to be handled correctly by its clients. It is required as part of the _UnstructuredDataReactiveResult_ and is used _as it-is_ in the HTTP response header. No validation is done by Rest.li.

*Setting Additional Headers*

More headers/metadata can be set using the ResourceContext. Here is an example to add a 'disposition' header to the response:

```java
getContext().setResponseHeader("Content-Disposition", "attachment; filename=\"filename.jpg\"");
```

<a id="nonstream"></a>

h2. Working with Non-Streaming Resources

*Highlights:*

* Non-streaming is a better choice for use cases that have lighter traffic and simpler network topology.
* Unlike the streaming counterpart, non-streaming resources has distinct synchronous and asynchronous interface. Generally, the async interface is recommended for larger data with longer initial fetch. For details on what to choose, refers to the main user guide.

<a id="nonstream-def"></a>

h3. Resource Definition

This defines an unstructured data resource with a synchronous interface.

```java
@RestLiCollection(name = "resumes", namespace = "com.mycompany")
public class ResumesResource extends CollectionUnstructuredDataResourceTemplate<String> {...}
```

<a id="nonstream-get"></a>

h3. Download/Get API

```java
public void get(String resumeId, @UnstructuredDataWriterParam UnstructuredDataWriter writer) {
  byte[] resumeData = fetchResumeDataFromSource(resumeId);
  writer.setContentType("application/pdf");
  writer.getOutputStream().write(resumeData);
}
```

*Get Response*

_UnstructuredDataWriter_ encapsulates the Get response and an instance of it is provided by the framework in the form of Get parameter _@UnstructuredDataWriterParam_.

*Writing Unstructured Data*

To return an unstructured data, simply write its raw bytes to the _OutputStream_ provided by the _UnstructuredDataWriter_ instance. All content should be written to the _OutputStream_ before Get method returns. Otherwise, an incomplete response could be sent.

*Warn*: Don't write to the @OutputStream@ asynchronously, use one of the asynchronous interfaces.

```java
@RestLiCollection(name = "resumes", namespace = "com.mycompany")
public class ResumesResource extends UnstructuredDataCollectionResourceAsyncTemplate<String> {
  public void get(String resumeId, @UnstructuredDataWriterParam UnstructuredDataWriter writer, Callback<Void> callback) {
    fetchResumeDataFromSource(resumeId, new Callback<ByteString>() {
      public onSuccess(ByteString resumeData) {
        writer.setContentType("application/pdf");
        writer.getOutputStream().write(resumeData);
        callback.onSuccess(null);
      }
      ...
    });
  }
}
```

*Setting the Content-Type*
