
#### HttpURLConnection to POST XML/Text data

> Class HttpURLConnection ectends [URLConnection](https://docs.oracle.com/javase/6/docs/api/java/net/URLConnection.html)

 * [Post XML date Stackoverflow](https://stackoverflow.com/q/2735839/5081877)

```java
String xmlStr = "...";
final HttpURLConnection httpURLConnection = (HttpURLConnection)new URL(s4).openConnection();
httpURLConnection.setDoInput(true);
httpURLConnection.setDoOutput(true);
httpURLConnection.setUseCaches(true);
httpURLConnection.setRequestProperty("HTTP_ACCEPT_ENCODING", "gzip, deflate");

if (!xmlStr.equals("")) {
	httpURLConnection.setRequestProperty("Content-type", "text/xml");
	final DataOutputStream dataOutputStream = new DataOutputStream(httpURLConnection.getOutputStream());
	dataOutputStream.writeBytes(xmlStr);
	dataOutputStream.close();
}

try {
	final String streamContent = this.getStreamContent(httpURLConnection.getInputStream(), httpURLConnection.getContentEncoding());
	if (httpURLConnection.getResponseCode() != 200) {
		throw new Exception(httpURLConnection.getResponseMessage());
	}
	
}

private String getStreamContent(final InputStream inputStream, final String s) throws IOException {
	final byte[] pump = InputStreamPump.pump(inputStream, 0);
	String s2;
	if (s == null) {
		s2 = new String(pump);
	}
	else {
		s2 = new String(pump, s);
	}
	return s2;
}


public class InputStreamPump
{
  // RETRYDELAY is in milliseconds
  static public byte[] pump(InputStream inputStream, int retryDelay) throws IOException
  {
    ByteArrayOutputStream byteBuffer = new ByteArrayOutputStream();

    int status = 0;
    while (status != -1)
    {
      int toRead = inputStream.available();

      if (toRead == 0) toRead = 1; // mandatory to counter a bug when using an https
      // connection: the inputstream provided in that case always return 0 when calling available()
      // until you have forced to read at least 1 byte

      byte[] buffer = null;
      if (toRead == 1)
      {
        buffer = new byte[1];
        int b = inputStream.read();
        if (b == -1)
        {
          status = -1;
        }
        else
        {
          buffer[0] = (byte) b;
          status = 1;
        }
      }
      else
      {
        buffer = new byte[toRead];
        status = inputStream.read(buffer);
       }

      if (status != -1)
      {
        byteBuffer.write(buffer, 0, status);
        
        if (retryDelay > 0)
        {
          try
          {
            Thread.sleep(retryDelay);
          }
          catch (InterruptedException ie)
          {
            //ignore
          }
        }
      }
    }

    return byteBuffer.toByteArray();
  }
}
```
