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
- [itemOrdersHistogram](../wiki/default#itemordershistogram)
- [listings](../wiki/default#listings)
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

[SteamMarket.ts:46](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L46)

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

[SteamMarket.ts:620](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L620)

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

[SteamMarket.ts:647](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L647)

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

[SteamMarket.ts:664](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L664)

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

[SteamMarket.ts:565](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L565)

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

[SteamMarket.ts:592](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L592)

___

### getCookies

▸ **getCookies**(): `string`[]

#### Returns

`string`[]

#### Defined in

[SteamMarket.ts:201](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L201)

___

### getCountry

▸ **getCountry**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:221](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L221)

___

### getCurrency

▸ **getCurrency**(): [`ECurrencyCode`](../wiki/ECurrencyCode)

#### Returns

[`ECurrencyCode`](../wiki/ECurrencyCode)

#### Defined in

[SteamMarket.ts:209](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L209)

___

### getDigits

▸ **getDigits**(): `number`

#### Returns

`number`

#### Defined in

[SteamMarket.ts:213](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L213)

___

### getLanguage

▸ **getLanguage**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:225](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L225)

___

### getSessionId

▸ **getSessionId**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:205](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L205)

___

### getUnits

▸ **getUnits**(): `number`

#### Returns

`number`

#### Defined in

[SteamMarket.ts:217](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L217)

___

### getVanityURL

▸ **getVanityURL**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:229](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L229)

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

[SteamMarket.ts:373](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L373)

___

### listings

▸ **listings**(`appId`, `marketHashName`): `Promise`<[`Listings`](../wiki/Listings)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |

#### Returns

`Promise`<[`Listings`](../wiki/Listings)\>

#### Defined in

[SteamMarket.ts:296](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L296)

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

[SteamMarket.ts:507](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L507)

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

[SteamMarket.ts:469](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L469)

___

### priceHistory

▸ **priceHistory**(`appId`, `marketHashName`): `Promise`<[`PriceHistory`](../wiki/PriceHistory)<[`PriceHistoryResponse`](../wiki/PriceHistoryResponse)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |

#### Returns

`Promise`<[`PriceHistory`](../wiki/PriceHistory)<[`PriceHistoryResponse`](../wiki/PriceHistoryResponse)\>\>

#### Defined in

[SteamMarket.ts:442](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L442)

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

[SteamMarket.ts:419](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L419)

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

[SteamMarket.ts:233](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L233)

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

[SteamMarket.ts:163](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L163)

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

[SteamMarket.ts:186](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L186)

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

[SteamMarket.ts:174](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L174)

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

[SteamMarket.ts:197](https://github.com/vladislav-puzyrev/steam-market/blob/5b4005b/src/SteamMarket.ts#L197)
