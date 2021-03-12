**all the private key and peer ids must be replaced by yourself**

# client config

- address: `55.55.55.55`
- peer id: `QmP8y3Z2J93Bka3rq2sdXRwwG9fKWmLwfkGpiHauSZqZuc`

```json
{
    "sk": "CAASqQkwggSlAgEAAoIBAQDQI/wJxFli26eJo5dVoBg+L49CtpUbDVuzNf8H26JiUv7nJQhs+A3DHQn5rdhB9T8KYhFqxtcVHOuOD7X244E2yNJ4rcp++iZvUQpjc/Q1O3Wfp2k7gFYraK9w0woZwtQ8o6Wrl2ce3RcJW5BdT8o5dZjbZDVBmFzbOLIcUhXLzixqWArg6EZ8eFy4sp+pph5N1mfFFv1QpwWFuQOSwlFCtljAqogs/m/k3I/tumy+BixS+6A+Ub6/+VtENc2A+qAPaXfZyDWkiYKvE5UrLoL8Go0q8o7L6e/LWl/YcbuGitRivfZVBJm+ToRM5IcQG0WK1/jnuq+W07wT0KE5BNIHAgMBAAECggEBALvysoVzSy/snyW3llEYhquosJmSW6QY9OQn7wn+d2yH+2tn0mrrtymn0DkolS5CMdHDamzb7p4/Bim64Bp3p1d8Eios7LyqUAiWymWx8CQddAJd3rV/FtCN8FZWCznl51Z2g4Ql7FU/Waz2hK7t/PLT0NrTaw+3cKn4UUUnjk0AV6XDhMjU1KBr8fFaJZaStTcRTnm+90xMQjdMNbOQPIzWWU6ZXwQ9IwNbZUqPgtaXTxRRUxCqSkfSoc7oEIFaNd8Tt2OffXyl8qf97q6IRJww5LwASJZw2CjVviMPbAsDiqXiDFaDe860N50GNC18s9mUj7DMu0QK574JCfIZ4qECgYEA4D1/LhEiAKc518ilBjX/YflzD4q/GWLZ8p3zHRtxWs1fNgsXAGiZg7cBuWNmjKqPQrMgM9DeXjRQYDKVtk53NnPMVbiGxBWNsRK7KQMJCQFazKOWj2l07p6uOmvsfZmcV/84CruMgHeXAuKevwWp4kKQw2HO5m1pdAXONXAXblcCgYEA7Z6/Cx9sg3iXKuOsEIWxdMApBn/NPfdYiHH4K8sUAJJoAGEmX49byQeFibe07bTU1S6auW6kobArs32o72o3+RCpDI4tTUo45grBjiShMyMiEPFNzC47wOpOOAwuYe2BIBTti5j8Q+t0PcrRYV0RPWUuiIAMjK/vhwobxUlKC9ECgYEAuSNtBr7UgQ+QXU1mmqsocF7BFdrrDm2kHoE0QRrwSxT3ACrF0euKm8oUHVkpSQhlAZ/c/Yr8nXC5z8LUAtHj8UxIL5oLgod9Fe6uIh1Eb2/z5LNH0p4yEfVnSgrjFYwnHiw0u/++8C5MuvAaOwLVEV7+IKJ3bZ52C3njmBE09z8CgYArnwvVP+SM0hN2NSt+MPzdwPUHE2kbKhAfpER5zaMTY80h3LPNsSSZZ/8UxBu704mKxS50QiKI6C1tmvDrWqWB3JQcEPGyEaEWYf0cWg8ZsyZq09GDXS1tAdZwJZRSN+aPfCgLi38r/MpvGY+MfyhODAgZ2N/058tiD/H/KrAkMQKBgQC7mo200wOOZplWX/LwA0GCzRRlYQgvy2wf/fnZtK1vFYkIUNG00EhXC38M3EQCRsg2vy4f2WGUkcy4GpQCnxxb35bT69U48i/K9t+m0mmKrmExX3kMdtw6PDgHGFU3PpzaARJMc47etdUge/5Di/fpXHRmwwtFBou53H/rwlSNxQ==",
    "listen": [
        "/ip4/0.0.0.0/tcp/5517",
        "/ip4/0.0.0.0/udp/5517/quic"
    ],
    "relaymode": null,
    "peer": [
        {
            "id": "QmTk1RTQD7UMw8DPKpnCVycGtoe5xLugdCeZ2BJwcdjATW",
            "address": "/ip4/66.66.66.66/tcp/5517"
        },
        {
            "id": "QmTk1RTQD7UMw8DPKpnCVycGtoe5xLugdCeZ2BJwcdjATW",
            "address": "/ip4/66.66.66.66/udp/5517/quic"
        },
        {
            "id": "QmXk2RYimzPCtWcR3k59SuGhNEw8exkmRcBH2vsnWFJqHE",
            "address": "/p2p/QmTk1RTQD7UMw8DPKpnCVycGtoe5xLugdCeZ2BJwcdjATW/p2p-circuit/p2p/QmXk2RYimzPCtWcR3k59SuGhNEw8exkmRcBH2vsnWFJqHE"
        }
    ],
    "ext": [
        {
            "enable": true,
            "loglevel": 9,
            "id": "pinger",
            "config": {
                "Target": "QmXk2RYimzPCtWcR3k59SuGhNEw8exkmRcBH2vsnWFJqHE",
                "TimeInterval": 1000000000
            }
        },
        {
            "enable": true,
            "loglevel": 9,
            "id": "pinger",
            "config": {
                "Target": "QmTk1RTQD7UMw8DPKpnCVycGtoe5xLugdCeZ2BJwcdjATW",
                "TimeInterval": 1000000000
            }
        },
        {
            "enable": true,
            "loglevel": 9,
            "id": "listentcp",
            "config": {
                "Target": "QmXk2RYimzPCtWcR3k59SuGhNEw8exkmRcBH2vsnWFJqHE",
                "ProtocolID": "simplehttpserver",
                "Listen": "127.0.0.1:1080",
                "IdleTimeout": 10000000000
            }
        }
    ]
}
```

# relay config

- address: `66.66.66.66`
- peer id: `QmTk1RTQD7UMw8DPKpnCVycGtoe5xLugdCeZ2BJwcdjATW`

```json
{
    "sk": "CAASpgkwggSiAgEAAoIBAQCqNVMm3k5GUThxiS/Ghwbvz8L4SMf1iehJXmSH5J7GZSAOWX94GiDL/3Gb2Hzp1eeQVLhc9pBbQmzUcw7MqpSNCfCLtNxucD/H4AVGaTeyUKvOxA7OLmvquwmjKKSicEwzXVAaLCzOTHploPGg9M9frnvpklFB804SlcGGQfP83Q95pf0LMCks9Vva8YmnxUlw7jTjBSH1YUWkDaA2dMx67sNqx8rnMhSWuCRf8+vC9Uocdyx4TrYSWy/QJD2y75k8qm2nH0Nrze0UkI+Ajul3XcUggMvjYTRfcceG9CEx4aC5RYDhWWSuifH8mx+z7AyqSascs8VuD5cQNVwfdZYNAgMBAAECggEAGw6TA1C/fKoYoOO/9n0sex65zaI0NzIO/OrGbFvJaZxVtjI/8yWkJQmcU7vcT4ezYdw12oFPfVJX3oXTynErYCg+VtcPW3b4jJtt+z1qnyv3w8yi1d/HQ+8rnwYs9a2IT3n7680t6jV6F4G4J3ADLyCbjgu2Yxd8R7QKqX7+fCmdfVOi6OrNxR5QCkaZleNU2mOcOAFYs+s25Qd7vmUq4PjGdYoameTXwwRH3TfIjVKTXSf87FQXuSuUoxqN1C+/v0atpKOHodR3K693zbATyylvpU+sxD4CUZ5L69gclDsoEo1N4d81VKclAtW2nasWsCMAQ/u8gQWitp6A/oR+wQKBgQDc4n02eHAfsFDIlLgO2aBSvNKwue6ma5bNnkmKgcvvhFRxwYFFGThU+xR9QsG9Gk+Owbo3BNPibWzVIOBwawfElH08ksEVbZx7ePPz/HV/CXGPA5HlOPfx4Yaf9fUn3w+effQD9iykdPRQ5i04PmZ7X5v4psvUbAcrhZnCIpb6tQKBgQDFRGtcv7m6weMb+7QzMB5PkNvO+D9nTuqXE52iQ/I01RgMNeqqd6PmPW0HvzBemQpdirhi5Awyzve+7NCuAYoP81voHW5XiWuoJ+g0xeiHS+7L13U2353uHiroaSNU0wxJvvIidi5kbJYH2g+CO+4kD1Fw060Niv+hJzSNbjZM+QKBgCXTZ2vnjhPvJrZiuW5ZmFny2gXHoXXAYO/PVnqwpZLbz3Y3lAKYQgxTfvvAbdsLYWpqBJCddAeHg6av3Z+CxK7GWvf/ja80uSJv4R78McbSgC7khpyBd/xlCZ/lB9mPGmai3SG8i4KSQLCF6mKCVRx1kAkxzyAOa9/pHh6fu8ktAoGADQoUvrC9qiaeyH6+zpNjrYa5wNiP+FgzEYFubgdnvy5GxKfbtyDpaJKu3lA49kfPc5dz0LWaSNF9dtVYhef8JEnFzXYEkSy4PQlGRBbA5BCU3EyFpvbpDZBY7bvlZfn9WfKRNs3xCxpSYHp9g/JKL4ADth2H1tlVRGW/B4o9dKECgYAFHq91FAhW08ZaloT8s5a2rjqM8T1dBgKyqocBvIWdhPaL2x2si/MiMwteyBbDivoqq/o4J5xGndwoxHgQ4yvU4DqNtuYBC9KmUVez99vBySKYz5LTiWDZ1MpCHOrK3omUpBsOqwOX7/O0x02cw5oLF87IzSdsPmH6Tv4CPbycSA==",
    "listen": [
        "/ip4/0.0.0.0/tcp/5517",
        "/ip4/0.0.0.0/udp/5517/quic"
    ],
    "relaymode": null,
    "peer": null,
    "ext": [
        {
            "enable": true,
            "loglevel": 9,
            "id": "commander",
            "config": {
                "Name": "python3",
                "Args": [
                    "-m",
                    "http.server",
                    "1080"
                ]
            }
        },
        {
            "enable": true,
            "loglevel": 9,
            "id": "forwardtcp",
            "config": {
                "WhiteList": [
                    "QmP8y3Z2J93Bka3rq2sdXRwwG9fKWmLwfkGpiHauSZqZuc"
                ],
                "ProtocolID": "simplehttpserver",
                "To": "127.0.0.1:1080",
                "IdleTimeout": 10000000000
            }
        },
        {
            "enable": true,
            "loglevel": 9,
            "id": "pinger",
            "config": {
                "Target": "QmTk1RTQD7UMw8DPKpnCVycGtoe5xLugdCeZ2BJwcdjATW",
                "TimeInterval": 1000000000
            }
        }
    ]
}
```

# server config

- address: `44.44.44.44`
- peer id: `QmXk2RYimzPCtWcR3k59SuGhNEw8exkmRcBH2vsnWFJqHE`

```json
{
    "sk": "CAASpgkwggSiAgEAAoIBAQCqNVMm3k5GUThxiS/Ghwbvz8L4SMf1iehJXmSH5J7GZSAOWX94GiDL/3Gb2Hzp1eeQVLhc9pBbQmzUcw7MqpSNCfCLtNxucD/H4AVGaTeyUKvOxA7OLmvquwmjKKSicEwzXVAaLCzOTHploPGg9M9frnvpklFB804SlcGGQfP83Q95pf0LMCks9Vva8YmnxUlw7jTjBSH1YUWkDaA2dMx67sNqx8rnMhSWuCRf8+vC9Uocdyx4TrYSWy/QJD2y75k8qm2nH0Nrze0UkI+Ajul3XcUggMvjYTRfcceG9CEx4aC5RYDhWWSuifH8mx+z7AyqSascs8VuD5cQNVwfdZYNAgMBAAECggEAGw6TA1C/fKoYoOO/9n0sex65zaI0NzIO/OrGbFvJaZxVtjI/8yWkJQmcU7vcT4ezYdw12oFPfVJX3oXTynErYCg+VtcPW3b4jJtt+z1qnyv3w8yi1d/HQ+8rnwYs9a2IT3n7680t6jV6F4G4J3ADLyCbjgu2Yxd8R7QKqX7+fCmdfVOi6OrNxR5QCkaZleNU2mOcOAFYs+s25Qd7vmUq4PjGdYoameTXwwRH3TfIjVKTXSf87FQXuSuUoxqN1C+/v0atpKOHodR3K693zbATyylvpU+sxD4CUZ5L69gclDsoEo1N4d81VKclAtW2nasWsCMAQ/u8gQWitp6A/oR+wQKBgQDc4n02eHAfsFDIlLgO2aBSvNKwue6ma5bNnkmKgcvvhFRxwYFFGThU+xR9QsG9Gk+Owbo3BNPibWzVIOBwawfElH08ksEVbZx7ePPz/HV/CXGPA5HlOPfx4Yaf9fUn3w+effQD9iykdPRQ5i04PmZ7X5v4psvUbAcrhZnCIpb6tQKBgQDFRGtcv7m6weMb+7QzMB5PkNvO+D9nTuqXE52iQ/I01RgMNeqqd6PmPW0HvzBemQpdirhi5Awyzve+7NCuAYoP81voHW5XiWuoJ+g0xeiHS+7L13U2353uHiroaSNU0wxJvvIidi5kbJYH2g+CO+4kD1Fw060Niv+hJzSNbjZM+QKBgCXTZ2vnjhPvJrZiuW5ZmFny2gXHoXXAYO/PVnqwpZLbz3Y3lAKYQgxTfvvAbdsLYWpqBJCddAeHg6av3Z+CxK7GWvf/ja80uSJv4R78McbSgC7khpyBd/xlCZ/lB9mPGmai3SG8i4KSQLCF6mKCVRx1kAkxzyAOa9/pHh6fu8ktAoGADQoUvrC9qiaeyH6+zpNjrYa5wNiP+FgzEYFubgdnvy5GxKfbtyDpaJKu3lA49kfPc5dz0LWaSNF9dtVYhef8JEnFzXYEkSy4PQlGRBbA5BCU3EyFpvbpDZBY7bvlZfn9WfKRNs3xCxpSYHp9g/JKL4ADth2H1tlVRGW/B4o9dKECgYAFHq91FAhW08ZaloT8s5a2rjqM8T1dBgKyqocBvIWdhPaL2x2si/MiMwteyBbDivoqq/o4J5xGndwoxHgQ4yvU4DqNtuYBC9KmUVez99vBySKYz5LTiWDZ1MpCHOrK3omUpBsOqwOX7/O0x02cw5oLF87IzSdsPmH6Tv4CPbycSA==",
    "listen": [
        "/ip4/0.0.0.0/tcp/5517",
        "/ip4/0.0.0.0/udp/5517/quic"
    ],
    "relaymode": null,
    "peer": [
        {
            "id": "QmTk1RTQD7UMw8DPKpnCVycGtoe5xLugdCeZ2BJwcdjATW",
            "address": "/ip4/66.66.66.66/tcp/5517"
        },
        {
            "id": "QmTk1RTQD7UMw8DPKpnCVycGtoe5xLugdCeZ2BJwcdjATW",
            "address": "/ip4/66.66.66.66/udp/5517/quic"
        }
    ],
    "ext": [
        {
            "enable": true,
            "loglevel": 9,
            "id": "commander",
            "config": {
                "Name": "python3",
                "Args": [
                    "-m",
                    "http.server",
                    "1080"
                ]
            }
        },
        {
            "enable": true,
            "loglevel": 9,
            "id": "forwardtcp",
            "config": {
                "WhiteList": [
                    "QmP8y3Z2J93Bka3rq2sdXRwwG9fKWmLwfkGpiHauSZqZuc"
                ],
                "ProtocolID": "simplehttpserver",
                "To": "127.0.0.1:1080",
                "IdleTimeout": 10000000000
            }
        },
        {
            "enable": true,
            "loglevel": 9,
            "id": "pinger",
            "config": {
                "Target": "QmTk1RTQD7UMw8DPKpnCVycGtoe5xLugdCeZ2BJwcdjATW",
                "TimeInterval": 1000000000
            }
        }
    ]
}
```