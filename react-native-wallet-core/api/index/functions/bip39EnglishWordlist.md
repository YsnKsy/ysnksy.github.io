# Function: bip39EnglishWordlist()

> **bip39EnglishWordlist**(): readonly `string`[]

Defined in: mnemonic.ts:106

The 2048 words of the English BIP-39 wordlist, in index order: the list
`generateMnemonic` draws from and `validateMnemonic` accepts. Public data,
no secret: for word pickers, autocompletion, or decoy words in a backup
check. Read from the core once, then the same frozen array is returned.
It does not draw words at random: pick from it with your own randomness.

## Returns

readonly `string`[]
