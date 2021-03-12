# format

[carb](https://github.com/vang1ong7ang/carb) config file is in [JSON](vhttps://en.wikipedia.org/wiki/JSON) format

# structure

to see the whole structure, go to the [code](https://github.com/vang1ong7ang/carb/blob/master/app/mod.go)

## sk

the private key in string format

use the following command to generate a new private key

**note: the following command will overwrite the config file, thus, the old private key will get lost if there is no backup**

```
carb genkey
```

## listen

a list of listen addresses in [multiaddr](https://github.com/multiformats/multiaddr) format

use the following command to add new listen address (`/ip4/0.0.0.0/tcp/1234` as an example)

```
carb addlis -address=/ip4/0.0.0.0/tcp/1234
```

## relaymode

- `null`: never be a relay node
- `[1]`: relay node

use the following command to open relay mode

```
carb enablerelay
```

## peer

a list of seed peers

use the following command to add peer 

```
carb addpeer -id=QmcnsPyNX9wffpDet4zeZ2shPXAjzk3VHxJZ8hNVe3NYBa -address=/ip4/8.8.8.8/tcp/5517
```

use the following command to show your peer id

```
carb showid
```

## ext

TODO

# example

use the following command to generate a config file to `stdout`

```
carb genconfig -config=/dev/stdout
```