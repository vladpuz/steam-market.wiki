# Class: default

## Table of contents

### Constructors

- [constructor](../wiki/default#constructor)

### Methods

- [buyOrderStatus](../wiki/default#buyorderstatus)
- [cancelBuyOrder](../wiki/default#cancelbuyorder)
- [cancelSellOrder](../wiki/default#cancelsellorder)
- [createBuyOrder](../wiki/default#createbuyorder)
- [createSellOrder](../wiki/default#createsellorder)
- [getCookies](../wiki/default#getcookies)
- [getCountry](../wiki/default#getcountry)
- [getCurrency](../wiki/default#getcurrency)
- [getDigits](../wiki/default#getdigits)
- [getLanguage](../wiki/default#getlanguage)
- [getSessionId](../wiki/default#getsessionid)
- [getUnits](../wiki/default#getunits)
- [getVanityURL](../wiki/default#getvanityurl)
- [itemNameId](../wiki/default#itemnameid)
- [itemOrdersHistogram](../wiki/default#itemordershistogram)
- [myHistory](../wiki/default#myhistory)
- [myListings](../wiki/default#mylistings)
- [priceHistory](../wiki/default#pricehistory)
- [priceOverview](../wiki/default#priceoverview)
- [search](../wiki/default#search)
- [setCookies](../wiki/default#setcookies)
- [setCountry](../wiki/default#setcountry)
- [setCurrency](../wiki/default#setcurrency)
- [setVanityURL](../wiki/default#setvanityurl)

## Constructors

### constructor

• **new default**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | ``null`` \| [`MarketOptions`](../wiki/MarketOptions) |

#### Defined in

[SteamMarket.ts:45](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L45)

## Methods

### buyOrderStatus

▸ **buyOrderStatus**(`appId`, `marketHashName`, `buyOrderId`): `Promise`<[`BuyOrderStatus`](../wiki/BuyOrderStatus)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |
| `buyOrderId` | `number` |

#### Returns

`Promise`<[`BuyOrderStatus`](../wiki/BuyOrderStatus)\>

#### Defined in

[SteamMarket.ts:567](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L567)

___

### cancelBuyOrder

▸ **cancelBuyOrder**(`buyOrderId`): `Promise`<``null``\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `buyOrderId` | `number` |

#### Returns

`Promise`<``null``\>

#### Defined in

[SteamMarket.ts:594](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L594)

___

### cancelSellOrder

▸ **cancelSellOrder**(`listingId`): `Promise`<[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `listingId` | `number` |

#### Returns

`Promise`<[]\>

#### Defined in

[SteamMarket.ts:611](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L611)

___

### createBuyOrder

▸ **createBuyOrder**(`appId`, `options`): `Promise`<[`CreateBuyOrder`](../wiki/CreateBuyOrder)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `options` | [`CreateBuyOrderOptions`](../wiki/CreateBuyOrderOptions) |

#### Returns

`Promise`<[`CreateBuyOrder`](../wiki/CreateBuyOrder)\>

#### Defined in

[SteamMarket.ts:512](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L512)

___

### createSellOrder

▸ **createSellOrder**(`appId`, `options`): `Promise`<[`CreateSellOrder`](../wiki/CreateSellOrder)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `options` | [`CreateSellOrderOptions`](../wiki/CreateSellOrderOptions) |

#### Returns

`Promise`<[`CreateSellOrder`](../wiki/CreateSellOrder)\>

#### Defined in

[SteamMarket.ts:539](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L539)

___

### getCookies

▸ **getCookies**(): `string`[]

#### Returns

`string`[]

#### Defined in

[SteamMarket.ts:200](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L200)

___

### getCountry

▸ **getCountry**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:220](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L220)

___

### getCurrency

▸ **getCurrency**(): [`ECurrencyCode`](../wiki/ECurrencyCode)

#### Returns

[`ECurrencyCode`](../wiki/ECurrencyCode)

#### Defined in

[SteamMarket.ts:208](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L208)

___

### getDigits

▸ **getDigits**(): `number`

#### Returns

`number`

#### Defined in

[SteamMarket.ts:212](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L212)

___

### getLanguage

▸ **getLanguage**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:224](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L224)

___

### getSessionId

▸ **getSessionId**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:204](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L204)

___

### getUnits

▸ **getUnits**(): `number`

#### Returns

`number`

#### Defined in

[SteamMarket.ts:216](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L216)

___

### getVanityURL

▸ **getVanityURL**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:228](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L228)

___

### itemNameId

▸ **itemNameId**(`appId`, `marketHashName`): `Promise`<[`ItemNameId`](../wiki/ItemNameId)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |

#### Returns

`Promise`<[`ItemNameId`](../wiki/ItemNameId)\>

#### Defined in

[SteamMarket.ts:295](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L295)

___

### itemOrdersHistogram

▸ **itemOrdersHistogram**(`appId`, `marketHashName`, `itemNameId`): `Promise`<[`ItemOrdersHistogram`](../wiki/ItemOrdersHistogram)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |
| `itemNameId` | `number` |

#### Returns

`Promise`<[`ItemOrdersHistogram`](../wiki/ItemOrdersHistogram)\>

#### Defined in

[SteamMarket.ts:320](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L320)

___

### myHistory

▸ **myHistory**(`start?`, `count?`): `Promise`<[`MyHistory`](../wiki/MyHistory)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | ``null`` \| `number` |
| `count?` | ``null`` \| `number` |

#### Returns

`Promise`<[`MyHistory`](../wiki/MyHistory)\>

#### Defined in

[SteamMarket.ts:454](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L454)

___

### myListings

▸ **myListings**(`start?`, `count?`): `Promise`<[`MyListings`](../wiki/MyListings)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | ``null`` \| `number` |
| `count?` | ``null`` \| `number` |

#### Returns

`Promise`<[`MyListings`](../wiki/MyListings)\>

#### Defined in

[SteamMarket.ts:416](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L416)

___

### priceHistory

▸ **priceHistory**(`appId`, `marketHashName`): `Promise`<[`PriceHistory`](../wiki/PriceHistory)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |

#### Returns

`Promise`<[`PriceHistory`](../wiki/PriceHistory)\>

#### Defined in

[SteamMarket.ts:389](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L389)

___

### priceOverview

▸ **priceOverview**(`appId`, `marketHashName`): `Promise`<[`PriceOverview`](../wiki/PriceOverview)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |

#### Returns

`Promise`<[`PriceOverview`](../wiki/PriceOverview)\>

#### Defined in

[SteamMarket.ts:366](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L366)

___

### search

▸ **search**(`appId`, `options?`): `Promise`<[`Search`](../wiki/Search)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `options?` | ``null`` \| [`SearchOptions`](../wiki/SearchOptions) |

#### Returns

`Promise`<[`Search`](../wiki/Search)\>

#### Defined in

[SteamMarket.ts:232](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L232)

___

### setCookies

▸ **setCookies**(`cookies`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cookies` | `string`[] |

#### Returns

`void`

#### Defined in

[SteamMarket.ts:162](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L162)

___

### setCountry

▸ **setCountry**(`country`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `country` | `string` |

#### Returns

`void`

#### Defined in

[SteamMarket.ts:185](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L185)

___

### setCurrency

▸ **setCurrency**(`currency`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `currency` | [`ECurrencyCode`](../wiki/ECurrencyCode) |

#### Returns

`void`

#### Defined in

[SteamMarket.ts:173](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L173)

___

### setVanityURL

▸ **setVanityURL**(`vanityURL`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `vanityURL` | `string` |

#### Returns

`void`

#### Defined in

[SteamMarket.ts:196](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/SteamMarket.ts#L196)
