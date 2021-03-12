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
carb listen -address=/ip4/0.0.0.0/tcp/1234
```

## relaymode

- `null`: never be a relay node
- `[1]`: relay node

## peer

a list of seed peers



## ext

# example

use the following command to generate a config file to `stdout`

```
carb genconfig -config=/dev/stdout
```