---
title: Content-Type {Encoder, Decoder}
weight: 7
---

# Content-Type {Encoder, Decoder}

 Resty v3 provides an extensible way to handle Request and Response content types. Out-of-the-box, it handles using Go built-in package -

* `JSON` content-type using [`json.Encoder`]({{% param Resty.GoDoc %}}/encoding/json#Encoder) and [`json.Decoder`]({{% param Resty.GoDoc %}}/encoding/json#Decoder)
* `XML` content-type using [`xml.Encoder`]({{% param Resty.GoDoc %}}/encoding/xml#Encoder) and [`xml.Decoder`]({{% param Resty.GoDoc %}}/encoding/xml#Decoder)

> [!NOTE]
> **NOTE:**
> * User-defined encoder/decoder takes priority over default ones.
> * Add method overwrites encoder/decoder if `Content-Type` key already exists.
> * Resty v3 uses a streaming approach by default to handle JSON and XML content types, improving memory efficiency. Resty also provides the [In-Memory Marshal and Unmarshal]({{% relref "#in-memory-marshal-and-unmarshal" %}}) section.
> * Content-Type encoder and decoder keys are case-insensitive.

## Examples

```go
c := resty.New()
defer c.Close()

c.AddContentTypeEncoder("http content type key here", func(w io.Writer, v any) error {
    // logic goes here

    return nil
})

c.AddContentTypeDecoder("http content type key here", func(r io.Reader, v any) error {
    // logic goes here

    return nil
})
```

## Opt in to `encoding/json/v2`

In an application whose `go.mod` declares Go 1.27 or later, use `encoding/json/v2` for
ordinary HTTP JSON requests and responses on a Resty client. Wrap the variadic
Go functions to match Resty's codec signatures:

```go
package example

import (
	jsonv2 "encoding/json/v2"
	"io"

	"resty.dev/v3"
)

func useJSONV2(c *resty.Client) {
	c.AddContentTypeEncoder("json", func(w io.Writer, v any) error {
		return jsonv2.MarshalWrite(w, v)
	})
	c.AddContentTypeDecoder("json", func(r io.Reader, v any) error {
		return jsonv2.UnmarshalRead(r, v)
	})
}
```

The `json` key replaces Resty's JSON fallback for this client; an exact
registered content type still takes precedence. The fallback is used for
structured request bodies and auto-parsed results or errors. Pre-encoded
request bodies are sent as provided. When JSON HTML escaping is disabled
on a request, Resty's built-in encoder still handles the JSON body. Typed SSE
event data also uses Resty's built-in JSON decoder. The opt-in does not change
Resty's default codecs or minimum Go version.

## In Memory Marshal and Unmarshal

Resty v3 provides in-memory marshal and unmarshal for `JSON` and `XML` content types using Go’s built-in packages.

```go
c := resty.New()
defer c.Close()

// JSON
c.AddContentTypeEncoder("application/json", resty.InMemoryJSONMarshal)
c.AddContentTypeDecoder("application/json", resty.InMemoryJSONUnmarshal)

// XML
c.AddContentTypeEncoder("application/xml", resty.InMemoryXMLMarshal)
c.AddContentTypeDecoder("application/xml", resty.InMemoryXMLUnmarshal)
```


## Methods

* [Client.AddContentTypeEncoder]({{% godoc v3 %}}Client.AddContentTypeEncoder)
* [Client.AddContentTypeDecoder]({{% godoc v3 %}}Client.AddContentTypeDecoder)
* [Client.ContentTypeEncoders]({{% godoc v3 %}}Client.ContentTypeEncoders)
* [Client.ContentTypeDecoders]({{% godoc v3 %}}Client.ContentTypeDecoders)
