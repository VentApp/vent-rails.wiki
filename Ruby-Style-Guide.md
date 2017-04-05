## Ruby Style Guide
### Hash Params
Method calls with hash params should always encapsulate the hash in parentheses.

    methodcall param1, (hashKey1: value1, hashKey2: value2)
    methodcall param1, (:hashKey1 => value1, :hashKey2 => value2)