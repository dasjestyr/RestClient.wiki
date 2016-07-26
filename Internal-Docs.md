# Provausio.Rest.Client

<table>
<tbody>
<tr>
<td><a href="#formurlencodedcontent">FormUrlEncodedContent</a></td>
<td><a href="#xmldatacontractcontent">XmlDataContractContent</a></td>
</tr>
<tr>
<td><a href="#queryparametercollection">QueryParameterCollection</a></td>
</tr>
</tbody>
</table>


## FormUrlEncodedContent

Extends <a href="#system.net.http.formurlencodedcontent">System.Net.Http.FormUrlEncodedContent</a>. Provides a ctor that will serializes all public properties to a form post string.

### Constructor(nameValueCollection)

Initializes a new instance of the <a href="#formurlencodedcontent">FormUrlEncodedContent</a> class.

| Name | Description |
| ---- | ----------- |
| nameValueCollection | *System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String*<br>The name value collection. |

### Constructor(parametersObject)

Initializes a new instance of the <a href="#formurlencodedcontent">FormUrlEncodedContent</a> class.

| Name | Description |
| ---- | ----------- |
| parametersObject | *System.Object*<br>The parameters object. |


## XmlDataContractContent

Serializes a properly <a href="#system.runtime.serialization.datacontractattribute">System.Runtime.Serialization.DataContractAttribute</a>-decorated object to xml and adds it to the content stream.

#### See also

- <a href="#.bytearraycontent">.ByteArrayContent</a>

### Constructor(content, offset, count)

Initializes a new instance of the <a href="#xmldatacontractcontent">XmlDataContractContent</a> class.

| Name | Description |
| ---- | ----------- |
| content | *System.Byte[]*<br>The content used to initialize the <a href="#system.net.http.bytearraycontent">System.Net.Http.ByteArrayContent</a>. |
| offset | *System.Int32*<br>The offset, in bytes, in the content parameter used to initialize the <a href="#system.net.http.bytearraycontent">System.Net.Http.ByteArrayContent</a>. |
| count | *System.Int32*<br>The number of bytes in the content starting from the offset parameter used to initialize the <a href="#system.net.http.bytearraycontent">System.Net.Http.ByteArrayContent</a>. |

### Constructor(content)

Initializes a new instance of the <a href="#xmldatacontractcontent">XmlDataContractContent</a> class.

| Name | Description |
| ---- | ----------- |
| content | *System.Byte[]*<br>The content used to initialize the <a href="#system.net.http.bytearraycontent">System.Net.Http.ByteArrayContent</a>. |

### Constructor(objectType, content)

Initializes a new instance of the <a href="#xmldatacontractcontent">XmlDataContractContent</a> class.

| Name | Description |
| ---- | ----------- |
| objectType | *System.Type*<br>Type of the object. |
| content | *System.Object*<br>The content. |

### Provausio.Rest.Client.Ext.HttpResponseMessageExt.Deserialize\`\`1(response, format)

Deserializes the specified format.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| response | *System.Net.Http.HttpResponseMessage*<br>The response. |
| format | *Provausio.Rest.Client.Infrastructure.BodyFormat*<br>The format. |

#### Returns



### Provausio.Rest.Client.Infrastructure.BodyFormat.Binary

Byte array

### Provausio.Rest.Client.Infrastructure.BodyFormat.Json

application/json

### Provausio.Rest.Client.Infrastructure.BodyFormat.String

text/plain

### Provausio.Rest.Client.Infrastructure.BodyFormat.Unspecified

The value was not explicitly set

### Provausio.Rest.Client.Infrastructure.BodyFormat.Xml

application/xml


## QueryParameterCollection



#### See also

- <a href="#system.collections.generic.dictionary\`2">System.Collections.Generic.Dictionary\`2</a>

### Constructor

Initializes a new instance of the <a href="#queryparametercollection">QueryParameterCollection</a> class.

### Constructor(parameters)

Initializes a new instance of the <a href="#queryparametercollection">QueryParameterCollection</a> class.

| Name | Description |
| ---- | ----------- |
| parameters | *System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String*<br>The parameters. |

### Constructor(parameters)

Initializes a new instance of the <a href="#queryparametercollection">QueryParameterCollection</a> class.

| Name | Description |
| ---- | ----------- |
| parameters | *System.Object*<br>The parameters. |

### Add(parameters)

Adds the specified parameters.

| Name | Description |
| ---- | ----------- |
| parameters | *System.Object*<br>The parameters. |

### ToString

Returns a <a href="#system.string">System.String</a> that represents this instance.

#### Returns

A <a href="#system.string">System.String</a> that represents this instance.

### Provausio.Rest.Client.Infrastructure.Scheme.Ftp

File Transfer Protocol

### Provausio.Rest.Client.Infrastructure.Scheme.Http

Hypertext Transfer Protocol

### Provausio.Rest.Client.Infrastructure.Scheme.Https

Hypertext Transfer Protocol Secure

### Provausio.Rest.Client.Infrastructure.Scheme.Unspecified

Default fault. The value was not explicitly set

### Provausio.Rest.Client.IResourceBuilder.AsClient

Returns the attached client.

#### Returns



### Provausio.Rest.Client.IResourceBuilder.BuildUri

Builds the URI.

#### Returns



### Provausio.Rest.Client.IResourceBuilder.WithClient(client)

Sets the attatched client.

| Name | Description |
| ---- | ----------- |
| client | *Provausio.Rest.Client.RestClient*<br>The client. |

### Provausio.Rest.Client.IResourceBuilder.WithHost(host)

Sets the host authority.

| Name | Description |
| ---- | ----------- |
| host | *System.String*<br>The host. |

#### Returns



### Provausio.Rest.Client.IResourceBuilder.WithPath(path)

Adds the resource/path to the host authority.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>The path. |

#### Returns



### Provausio.Rest.Client.IResourceBuilder.WithPort(port)

Sets the port.

| Name | Description |
| ---- | ----------- |
| port | *System.UInt32*<br>The port. |

#### Returns



*System.ArgumentException:* Invalid port range

### Provausio.Rest.Client.IResourceBuilder.WithQueryParameters(parameters)

Adds the key value pairs to the resource as a query string

| Name | Description |
| ---- | ----------- |
| parameters | *System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String*<br>The parameters. |

#### Returns



*System.ArgumentException:* 

### Provausio.Rest.Client.IResourceBuilder.WithQueryParameters(parameters)

Adds object properties to the resource as a query string

| Name | Description |
| ---- | ----------- |
| parameters | *System.Object*<br>The parameters. |

#### Returns



*System.ArgumentNullException:* Object is null, nothing to add

### Provausio.Rest.Client.IResourceBuilder.WithScheme(scheme)

Sets the scheme.

| Name | Description |
| ---- | ----------- |
| scheme | *Provausio.Rest.Client.Infrastructure.Scheme*<br>The scheme. |

#### Returns



### Provausio.Rest.Client.IResourceBuilder.WithSegmentPair(name, value)

Adds a key value pair to the resource as a key/value segement

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>The name. |
| value | *System.String*<br>The value. |

#### Returns



*System.ArgumentNullException:* 

### Provausio.Rest.Client.ResourceBuilder.Constructor

Initializes a new instance of the <a href="#provausio.rest.client.resourcebuilder">Provausio.Rest.Client.ResourceBuilder</a> class.

### Provausio.Rest.Client.ResourceBuilder.Constructor(scheme, host)

Initializes a new instance of the <a href="#provausio.rest.client.resourcebuilder">Provausio.Rest.Client.ResourceBuilder</a> class.

| Name | Description |
| ---- | ----------- |
| scheme | *Provausio.Rest.Client.Infrastructure.Scheme*<br>The scheme. |
| host | *System.String*<br>The host. |

### Provausio.Rest.Client.ResourceBuilder.Constructor(client, scheme, host)

Initializes a new instance of the <a href="#provausio.rest.client.resourcebuilder">Provausio.Rest.Client.ResourceBuilder</a> class.

| Name | Description |
| ---- | ----------- |
| client | *Provausio.Rest.Client.RestClient*<br>The client to which this builder will be attached. |
| scheme | *Provausio.Rest.Client.Infrastructure.Scheme*<br>The scheme. |
| host | *System.String*<br>The host. |

*System.ArgumentException:* Must specify scheme! or Must specify host name

*System.ArgumentException:* Must specify scheme! or Must specify host name

### Provausio.Rest.Client.ResourceBuilder.Constructor(client)

Initializes a new instance of the <a href="#provausio.rest.client.resourcebuilder">Provausio.Rest.Client.ResourceBuilder</a> class.

| Name | Description |
| ---- | ----------- |
| client | *Provausio.Rest.Client.RestClient*<br>The client. |

### Provausio.Rest.Client.ResourceBuilder.AsClient

Returns the attached client.

#### Returns



### Provausio.Rest.Client.ResourceBuilder.BuildUri

Builds the URI.

#### Returns



### Provausio.Rest.Client.ResourceBuilder.WithHost(host)

Sets the host authority.

| Name | Description |
| ---- | ----------- |
| host | *System.String*<br>The host. |

#### Returns



### Provausio.Rest.Client.ResourceBuilder.WithPath(path)

Adds the resource/path to the host authority.

| Name | Description |
| ---- | ----------- |
| path | *System.String*<br>The path. |

#### Returns



### Provausio.Rest.Client.ResourceBuilder.WithPort(port)

Sets the port.

| Name | Description |
| ---- | ----------- |
| port | *System.UInt32*<br>The port. |

#### Returns



*System.ArgumentException:* Invalid port range

### Provausio.Rest.Client.ResourceBuilder.WithQueryParameters(parameters)

Adds the key value pairs to the resource as a query string

| Name | Description |
| ---- | ----------- |
| parameters | *System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String*<br>The parameters. |

#### Returns



*System.ArgumentException:* 

### Provausio.Rest.Client.ResourceBuilder.WithQueryParameters(parameters)

Adds object properties to the resource as a query string

| Name | Description |
| ---- | ----------- |
| parameters | *System.Object*<br>The parameters. |

#### Returns



*System.ArgumentNullException:* Object is null, nothing to add

### Provausio.Rest.Client.ResourceBuilder.WithScheme(scheme)

Sets the scheme.

| Name | Description |
| ---- | ----------- |
| scheme | *Provausio.Rest.Client.Infrastructure.Scheme*<br>The scheme. |

#### Returns



### Provausio.Rest.Client.ResourceBuilder.WithSegmentPair(name, value)

Adds a key value pair to the resource as a key/value segement

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>The name. |
| value | *System.String*<br>The value. |

#### Returns



*System.ArgumentNullException:* 

### Provausio.Rest.Client.RestClient.Constructor

Initializes a new instance of the <a href="#provausio.rest.client.restclient">Provausio.Rest.Client.RestClient</a> class.

### Provausio.Rest.Client.RestClient.Constructor(builder)

Initializes a new instance of the <a href="#provausio.rest.client.restclient">Provausio.Rest.Client.RestClient</a> class.

| Name | Description |
| ---- | ----------- |
| builder | *Provausio.Rest.Client.IResourceBuilder*<br>The builder. |

### Provausio.Rest.Client.RestClient.DeleteAsync

Executes a DELETE request asychronously

#### Returns



### Provausio.Rest.Client.RestClient.GetAsync

Executes a GET request asychronously

#### Returns



### Provausio.Rest.Client.RestClient.Handler

Gets or sets the handler.

#### Value

The handler.

### Provausio.Rest.Client.RestClient.PostAsync

Executes a POST request asychronously

#### Returns



### Provausio.Rest.Client.RestClient.PostAsync(content)

Executes a POST request asychronously. Will also attach a payload with the request.

| Name | Description |
| ---- | ----------- |
| content | *System.Net.Http.HttpContent*<br>The content. |

#### Returns



### Provausio.Rest.Client.RestClient.PutAsync

Executes a PUT request asychronously. Will also attach a payload with the request.

#### Returns



### Provausio.Rest.Client.RestClient.PutAsync(content)

Executes a PUT request asychronously. Will also attach a payload with the request.

| Name | Description |
| ---- | ----------- |
| content | *System.Net.Http.HttpContent*<br>The content. |

#### Returns


