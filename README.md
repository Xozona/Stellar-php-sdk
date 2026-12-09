# [Stellar SDK for PHP](https://github.com/Soneso/stellar-php-sdk)

[![Latest Stable Version](https://img.shields.io/packagist/v/soneso/stellar-php-sdk.svg)](https://packagist.org/packages/soneso/stellar-php-sdk)
[![Total Downloads](https://img.shields.io/packagist/dt/soneso/stellar-php-sdk.svg)](https://packagist.org/packages/soneso/stellar-php-sdk)
[![codecov](https://codecov.io/gh/Soneso/stellar-php-sdk/branch/main/graph/badge.svg)](https://codecov.io/gh/Soneso/stellar-php-sdk)
[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue)](https://deepwiki.com/Soneso/stellar-php-sdk)

Build and sign Stellar transactions, query [Horizon](https://developers.stellar.org/docs/data/apis/horizon), and interact with [Soroban](https://developers.stellar.org/docs/build/smart-contracts/overview) smart contracts via RPC. Communicate with anchors and external services using built-in support for 23 Stellar Ecosystem Proposals (SEPs).

## Features

- Build, sign, and submit transactions with a fluent, typed builder API.
- Query Horizon for accounts, balances, transactions, operations, effects, offers, and order books.
- Stream live ledger updates through server-sent event subscriptions.
- Deploy and invoke Soroban smart contracts over RPC, including Stellar Asset Contract helpers.
- Integrate with anchors and wallets through built-in support for 23 Stellar Ecosystem Proposals (SEPs).
- Encode and decode XDR, TXREP, and SEP-51 representations, with generated types kept current.
- Manage keys, muxed accounts, signed payloads, and BIP-39 mnemonics.
- Rely on full PHPDoc, a PHPStan level 6 gate, and a large unit-test suite.

## Table of contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Supported networks](#supported-networks)
- [Agent skill](#agent-skill)
- [Documentation](#documentation)
- [Compatibility](#compatibility)
- [Common tasks](#common-tasks)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Security](#security)
- [Community and support](#community-and-support)
- [Contributing](#contributing)
- [Versioning](#versioning)
- [Related SDKs](#related-sdks)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Requirements

- PHP 8.1 or newer.
- The `bcmath`, `gmp`, `mbstring`, and `sodium` extensions.
- [Composer](https://getcomposer.org/) 2.
- The `pcntl` extension is needed only for the streaming integration tests on Unix-like systems.

## Installation

```bash
composer require soneso/stellar-php-sdk
```

PHP 8.1 or newer. See [Requirements](#requirements) for the required extensions.

## Quick start

Import the SDK classes you use. The snippets assume the relevant builders and an `Asset`, `Network`, and `StellarSDK` instance are in scope.


### Send a payment

Transfer XLM between accounts:

```php
$payment = (new PaymentOperationBuilder($receiverId, Asset::native(), '100'))->build();
$tx = (new TransactionBuilder($account))->addOperation($payment)->build();
$tx->sign($senderKeyPair, Network::testnet());
$sdk->submitTransaction($tx);
```

### Trust an asset

Enable your account to receive a token (like USDC):

```php
$asset = Asset::createNonNativeAsset('USDC', $issuerAccountId);
$trustOp = (new ChangeTrustOperationBuilder($asset))->build();
$tx = (new TransactionBuilder($account))->addOperation($trustOp)->build();
$tx->sign($accountKeyPair, Network::testnet());
$sdk->submitTransaction($tx);
```

### Call a smart contract

Invoke a Soroban contract method:

```php
$client = SorobanClient::forClientOptions(new ClientOptions(
    sourceAccountKeyPair: $keyPair,
    contractId: 'CABC...',
    network: Network::testnet(),
    rpcUrl: 'https://soroban-testnet.stellar.org'
));
$result = $client->invokeMethod('hello', [XdrSCVal::forSymbol('World')]);
```

For complete walkthroughs, see the [documentation](docs/).

### Your first end-to-end transaction

This walkthrough creates two accounts on testnet, funds them with FriendBot, sends a payment, and reads the result. It matches the [quick-start guide](docs/quick-start.md).

```php
<?php
require 'vendor/autoload.php';

use Soneso\StellarSDK\Asset;
use Soneso\StellarSDK\Crypto\KeyPair;
use Soneso\StellarSDK\Network;
use Soneso\StellarSDK\PaymentOperationBuilder;
use Soneso\StellarSDK\StellarSDK;
use Soneso\StellarSDK\TransactionBuilder;
use Soneso\StellarSDK\Util\FriendBot;

$alice = KeyPair::random();
$bob = KeyPair::random();

FriendBot::fundTestAccount($alice->getAccountId());
FriendBot::fundTestAccount($bob->getAccountId());

$sdk = StellarSDK::getTestNetInstance();
$aliceAccount = $sdk->requestAccount($alice->getAccountId());

$payment = (new PaymentOperationBuilder($bob->getAccountId(), Asset::native(), '100'))->build();
$transaction = (new TransactionBuilder($aliceAccount))->addOperation($payment)->build();
$transaction->sign($alice, Network::testnet());

$response = $sdk->submitTransaction($transaction);
if ($response->isSuccessful()) {
    echo 'Payment sent: ' . $response->getHash() . PHP_EOL;
}
```

For the public network, replace `getTestNetInstance()` with `getPublicNetInstance()` and `Network::testnet()` with `Network::public()`.

## Supported networks

The `Network` helper supplies the passphrase for a network, and each client takes a Horizon or RPC URL:

| Network | Horizon |
|---------|---------|
| Public (mainnet) | `https://horizon.stellar.org` |
| Testnet | `https://horizon-testnet.stellar.org` |
| Futurenet | `https://horizon-futurenet.stellar.org` |
| Custom or local | your own passphrase and server URL |

Soroban RPC endpoints follow the same pattern, for example `https://soroban-testnet.stellar.org`. Always sign with the passphrase of the network you submit to; the network rejects a signature made for another passphrase.

## Agent Skill

This repository includes an [Agent Skill](https://agentskills.io) that teaches AI coding agents how to use this SDK. See [skills/](skills/) for installation instructions.

## Documentation

| Guide | Description |
|-------|-------------|
| [Quick start](docs/quick-start.md) | Your first transaction in 15 minutes |
| [Getting started](docs/getting-started.md) | Keys, accounts, and fundamentals |
| [SDK usage](docs/sdk-usage.md) | Transactions, operations, Horizon queries, streaming |
| [Soroban](docs/soroban.md) | Smart contract deployment and interaction |
| [SEPs](docs/sep/) | Anchor integration, authentication, KYC and the other supported SEPs |

[API reference](https://soneso.github.io/stellar-php-sdk/)

## Compatibility

- [Horizon API compatibility matrix](compatibility/horizon/COMPATIBILITY_MATRIX.md)
- [RPC API compatibility matrix](compatibility/rpc/RPC_COMPATIBILITY_MATRIX.md)
- [SEP support matrices](compatibility/sep/)

## Common tasks

Short, self-contained snippets for frequent jobs. The [SDK usage guide](docs/sdk-usage.md) has the full detail behind each one.

### Load an account and read its balances

```php
$sdk = StellarSDK::getTestNetInstance();
$account = $sdk->requestAccount($accountId);
foreach ($account->getBalances() as $balance) {
    echo $balance->getAssetType() . ' ' . $balance->getBalance() . PHP_EOL;
}
```

### Create a new account

```php
use Soneso\StellarSDK\CreateAccountOperationBuilder;

$createOp = (new CreateAccountOperationBuilder($newAccountId, '10'))->build();
```

### Trust an asset

```php
use Soneso\StellarSDK\AssetTypeCreditAlphanum4;
use Soneso\StellarSDK\ChangeTrustOperationBuilder;

$usd = new AssetTypeCreditAlphanum4('USD', $issuerAccountId);
$trustOp = (new ChangeTrustOperationBuilder($usd, '10000'))->build();
```

### Store data on an account

```php
use Soneso\StellarSDK\ManageDataOperationBuilder;

$setData = (new ManageDataOperationBuilder('config', 'production'))->build();
$deleteData = (new ManageDataOperationBuilder('config', null))->build();
```

### Stream incoming payments

```php
use Soneso\StellarSDK\Responses\Operations\OperationResponse;
use Soneso\StellarSDK\Responses\Operations\PaymentOperationResponse;

$sdk->payments()->forAccount($accountId)->cursor('now')->stream(function (OperationResponse $op) {
    if ($op instanceof PaymentOperationResponse) {
        echo $op->getAmount() . ' from ' . $op->getFrom() . PHP_EOL;
    }
});
```

### Call a Soroban contract

```php
use Soneso\StellarSDK\Soroban\Contract\ClientOptions;
use Soneso\StellarSDK\Soroban\Contract\SorobanClient;
use Soneso\StellarSDK\Xdr\XdrSCVal;

$client = SorobanClient::forClientOptions(new ClientOptions(
    sourceAccountKeyPair: $keyPair,
    contractId: $contractId,
    network: Network::testnet(),
    rpcUrl: 'https://soroban-testnet.stellar.org',
));
$result = $client->invokeMethod('hello', [XdrSCVal::forSymbol('World')]);
```

## FAQ

**Does the SDK support mainnet, testnet, and futurenet?**
Yes. Use `StellarSDK::getPublicNetInstance()` with `Network::public()`, `getTestNetInstance()` with `Network::testnet()`, or `getFutureNetInstance()` with `Network::futurenet()`. Always sign with the passphrase of the network you submit to.

**How do I fund a testnet account?**
Call `FriendBot::fundTestAccount($accountId)`. It only works on testnet; on the public network an existing funded account creates new accounts with `CreateAccountOperationBuilder`.

**Why must I load the account before building a transaction?**
The account holds the current sequence number that `TransactionBuilder` reads. A stale sequence number fails with `tx_bad_seq`, so reload the account and rebuild.

**Which PHP version and extensions are required?**
PHP 8.1 or newer with `bcmath`, `gmp`, `mbstring`, and `sodium`. See [Requirements](#requirements).

**Where is the API reference?**
The generated [API reference](https://soneso.github.io/stellar-php-sdk/) documents every public class and method. The guides under [docs/](docs/) cover tasks end to end.

## Troubleshooting

Most failures surface as a result code on the submission response. See [error handling](docs/sdk-usage.md#error-handling) for the full flow.

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `tx_bad_seq` | The account sequence number changed since you loaded it. | Reload the account with `requestAccount()` and rebuild the transaction. |
| `tx_insufficient_fee` | The fee is below the current network minimum. | Raise the fee for the current network load. |
| `tx_insufficient_balance` | Not enough XLM to cover the fee and reserves. | Fund the account and keep the minimum reserve available. |
| `op_no_trust` | The destination has no trustline for the asset. | Create the trustline on the destination first. |
| `op_underfunded` | The source lacks the asset amount. | Check the source balance against the amount sent. |
| `op_low_reserve` | The operation would drop the account below the minimum reserve. | Leave enough XLM for the base reserve and open trustlines. |
| A valid signature is rejected | Signed with the wrong network passphrase. | Sign with the passphrase of the target network. |

Wrap submission in a `try`/`catch` for `Soneso\StellarSDK\Exceptions\HorizonRequestException` and read `getHorizonErrorResponse()` for the detailed transaction and operation result codes.

## Development

- Install dependencies with `composer install --prefer-dist --no-progress`.
- Run the unit suite with `composer test` and static analysis with `composer analyse`.
- Build the API reference with `composer docs`.
- Read [CONTRIBUTING.md](CONTRIBUTING.md) for setup details and [AGENTS.md](AGENTS.md) for the definition of done.

## Security

Please report suspected vulnerabilities privately instead of opening a public issue. See [SECURITY.md](SECURITY.md) for the disclosure process and the supported versions. Do not include secret seeds or signed transaction envelopes in public reports.

## Community and support

If you are using this SDK, feedback helps improve it:

- [Report a bug](https://github.com/Soneso/stellar-php-sdk/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/Soneso/stellar-php-sdk/issues/new?template=feature_request.yml)
- [Ask a question or start a discussion](https://github.com/Soneso/stellar-php-sdk/discussions)
- Read [SUPPORT.md](SUPPORT.md) for the available support channels

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Versioning

This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html). See [CHANGELOG.md](CHANGELOG.md) for released changes.

## Related SDKs

The same capabilities are available for other platforms:

- [Stellar SDK for Flutter](https://github.com/Soneso/stellar_flutter_sdk)
- Other Stellar SDKs are listed in the [Stellar developer documentation](https://developers.stellar.org/docs/tools/sdks)

## License

Apache 2.0. See [LICENSE](LICENSE).

## Acknowledgements

This SDK is developed and maintained by [Soneso](https://soneso.com/) together with the Stellar community. It builds on the Stellar protocol and the work of the [Stellar Development Foundation](https://stellar.org/).

