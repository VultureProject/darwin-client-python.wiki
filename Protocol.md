This page explains the **Darwin packet object**, as well as the data structures for low-level networking code.

# DarwinPacket

A class used to create a Darwin packet.

## Attributes
- **\_fields\_** (`list`): a list containing the different tuples used to create a C-like structure to be able to talk to Darwin
- **DARWIN\_FILTER_CODE\_NO** (`int`): the default Darwin filter code, which basically means "no filter"
- **DEFAULT\_CERTITUDE\_LIST\_SIZE** (`int`): the default certitude list size, which is `1`, to allow FAMs (see flexible array members on C99) for both C and C++ code
- **DEFAULT\_MAX\_CERTITUDE\_SIZE** (`int`): the maximum number of certitudes that can be stored in the `darwinprotocol.DarwinPacket` object
- **RESPONSE\_TYPE** (`dict`): a dict used to associate packet type Python strings with their respective C enumerations
- **PACKET\_TYPE** (`dict`): a dict used to associate packet type Python strings with their respective C enumerations

## Methods

### \_\_init\_\_

```python
__init__(self,
         bytes_descr=None,
         packet_type="other",
         response_type="no",
         filter_code=DARWIN_FILTER_CODE_NO,
         certitude_list=None,
         certitude_size=0,
         body_size=0, )
```

Create a Darwin packet instance.

#### Parameters

- **bytes\_descr** (`bytes`): if provided, the Darwin packet will be reconstructed with the bytes given. Any other argument will be ignored
- **packet\_type** (`str`): the packet type to be sent. `"darwin"` for any packet coming from a Darwin filter, `"other"` for everything else
- **response\_type** (`str`): the response type which tells what Darwin is expected to do. `"no"` to not answer anything, `"back"` to answer back to us, `"darwin"` to send the answer to the next filter, and `"both"` to apply both the `"back"` and `"darwin"` response types
- **filter\_code** (`int`): the filter code to be provided
- **body\_size** (`int`): the size of the body sent to Darwin
- **event\_id** (`str`): a string that represents an UUID, associated with a Darwin call. Useful with asynchronous calls, to bind the results
- **certitude\_size** (`int`): the number of certitude values returned. Default is `0`
- **certitude\_list** (`list`): the Darwin certitude list. Default is `[]`. A certitude has to be superior or equal to `0`. If an error occurs, the certitude will be strictly superior to `100`
- **max\_certitude\_size** (`int`): the maximum number of certitudes that can be stored in the `darwinprotocol.DarwinPacket` object. Default is `darwinprotocol.DarwinPacket.DEFAULT_MAX_CERTITUDE_SIZE`
- **verbose** (`bool`): whether to print debug info or not. Default is `False`

### \_parse\_bytes

```python
_parse_bytes(self, bytes_descr)
```

Used internally when creating a Darwin packet from bytes.

#### Parameters

- **bytes\_descr** (`bytes`): the bytes which will reconstruct the Darwin packet

### get\_python\_descr

```python
get_python_descr(self)
```

Return the header converted to a Python dict object.

#### Returns

`dict`: the header content converted to a Python dict object.
