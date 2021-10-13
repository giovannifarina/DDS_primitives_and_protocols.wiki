Messages are represented by Python lists.

The FairLossLink implementations store the message (list) inside a JSON object and encode it in UTF-8 before sending. The framework supports the following data types as message content: int, str, float, list, dict, True, False, None ([reference](https://docs.python.org/3/library/json.html#encoders-and-decoders)).

<!--
Distributed applications may exchange several kind of messages. To cope with this need, the first element of a message may store a message tag. A message tag is a str having the prefix 'MT:', such as 'MT:REQUEST' or 'MT:RESPONSE'.
-->