# JSON-RPC extended

## Introduction

The RPC API conforms to the [JSON-RPC 2.0 Specification][json-rpc2] except that:

  - notifications can be sent by the server to the client;
  - it is allowed to send custom data (usually for data streaming) that is
    not a method invocation, in both text and binary formats.

The following syntax is used in method documentation. The arrows are a
documentation convention only and are not part of the transmitted data:

```text
--> data sent to server
<-- data sent to client
```

A member `id` of request objects must be a positive integer. Note that in all
examples the `id` member is set to `1` for simplicity.

## Data types

The parameter types and return value types of the RPC API are as follows:

  - *null* -- the JSON null;
  - *boolean* -- a JSON boolean;
  - *string* -- a JSON string;
  - *object* -- a JSON object;
  - *number* -- a JSON number;
  - *Int<N>* -- a JSON number representing an integer;
  - *Uint<N>* -- a JSON number representing an unsigned integer;
  - *Float<M>* -- a JSON number representing a floating-point number.

Where:
  - `N` is `8`, `16`, `32` or `64`;
  - `M` is `32` or `64`.

## Method parameter specification

Each method parameter specification includes its name, mandatory status
(either *mandatory* or *optional*), data type and description, for example:

```text
`parameterName` (*mandatory*, *string*) -- the example string parameter.
```

If the mandatory status is omitted, the parameter is mandatory.

## Error handling

Any RPC API method call may fail. In such a case, the method returns an error
object containing an error code instead of a result. Specific error responses
are described explicitly for every method that generates them. For all other
methods, the error response looks as follows:

```text
--> {"jsonrpc": "2.0", "method": "foo", "id": 1}
<-- {"jsonrpc": "2.0", "error": {"code": 1, "message": "Oops"}, "id": 1}
```

[json-rpc2]: https://www.jsonrpc.org/specification
