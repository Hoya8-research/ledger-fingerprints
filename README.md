# Edge or Luck - ledger fingerprints








One line per day: the date (UTC) and the SHA-256 chain head of a private ledger of trading-strategy tests. The ledger records each claim tested, the rule as frozen, and the verdict. Each row carries the hash of its own content plus the previous row's hash, so changing any old row changes every hash after it.








Publishing the chain head lets a third party later confirm that an entry existed on that date and was not changed afterwards. No strategy details, code or data are stored here.








| Date (UTC) | Ledger rows | Chain head (SHA-256) |
|---|---|---|
| 2026-12-03 | 151 | 5ed4eaee741ae1bc9ff3f2c01f10dcc6c7135c0ab8bf601d55359e27fb161e73 |
| 2026-12-03 (16:45 ET check) | 154 | 8cd004456a1db0980118db348ef80eea1715ca032a5544a173257e562a7d25ff |
| 2026-12-04 | 168 | 86f3ae2b54747709c229ccf98b62a7183dab42105620f7db30c83910b390e03b |
| 2026-12-05 | 172 | a524603da937ce50020dacd0b247f37fd7f3cd3db3ece2f69902b28f0e696ba0 |
| 2026-12-07 | 180 | 087a986ca73e4f88a654cd1e9e7cf9c1aeb756b308ef6387ab099695aca49fac |
| 2026-12-08 | 201 | cb676581054536fdab644527f9c35d21932f9fc70eeb2e353b699ddc99176cf4 |
| 2026-12-10 (Dec 9 check) | 229 | 2d2e1841ec755d55eb6b5fed0c16da63cc1e3374732542b0038ade7c34ca0467 |
| 2026-12-10 | 244 | 56d18d532ca682803b735345bc576114829f2ca7616cba22ab1d851da044968d |
| 2026-12-11 | 251 | b84b4a607053bc6b9d75041bf3422dd72c5019ed324dbdf2cb3b8eeb82b38368 |
| 2026-12-14 | 273 | e3fe1bf519c84a045f9f254ffe56ff5d1c29948fa9a08db3f63f45211f112a01 |
| 2026-12-15 | 277 | d36e9f788f3e82cbfb3d00dd1e3b8f2a2b89d04cfd8d762e78185813fead2bc8 |
| 2026-12-16 | 298 | d60f352c0a2605b6bfb185e3aa3442562bf893bffe9ad70060c768b656da07b8 |
