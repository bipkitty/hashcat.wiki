## Purpose
Our software is the **fastest open-source bitcoin wallet recovery tool** for users who lost some seed words and/or passphrase.  Existing bitcoin wallet crackers are CPU-limited or only work for "[brain wallets](https://en.bitcoin.it/wiki/Brainwallet)" which have been deprecated since 2013 with the release of the [BIP-39 mnemonic seed](https://en.bitcoin.it/wiki/BIP_0039) standard.

We leverage [hashcat](https://hashcat.net/wiki/doku.php?id=hashcat) which is the world’s fastest and most advanced password recovery tool.  Hashcat provides many necessary features such as multiple GPU detection, GPU-optimized algorithms, and passphrase guessing with custom dictionaries, character sets, and rules.

By following this guide, you can recover your lost bitcoins without having to rely on "wallet recovery services" who will charge up to 20% of your total wallet value.