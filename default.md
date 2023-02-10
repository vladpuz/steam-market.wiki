# Class: default

## Table of contents

### Constructors

- [constructor](../wiki/default#constructor)

### Methods

- [buyOrderStatus](../wiki/default#buyorderstatus)
- [buyOrderStatusQuery](../wiki/default#buyorderstatusquery)
- [cancelBuyOrder](../wiki/default#cancelbuyorder)
- [cancelBuyOrderQuery](../wiki/default#cancelbuyorderquery)
- [cancelSellOrder](../wiki/default#cancelsellorder)
- [cancelSellOrderQuery](../wiki/default#cancelsellorderquery)
- [createBuyOrder](../wiki/default#createbuyorder)
- [createBuyOrderQuery](../wiki/default#createbuyorderquery)
- [createSellOrder](../wiki/default#createsellorder)
- [createSellOrderQuery](../wiki/default#createsellorderquery)
- [getCookies](../wiki/default#getcookies)
- [getCountry](../wiki/default#getcountry)
- [getCurrency](../wiki/default#getcurrency)
- [getDigits](../wiki/default#getdigits)
- [getLanguage](../wiki/default#getlanguage)
- [getSessionId](../wiki/default#getsessionid)
- [getUnits](../wiki/default#getunits)
- [getVanityURL](../wiki/default#getvanityurl)
- [itemNameId](../wiki/default#itemnameid)
- [itemNameIdQuery](../wiki/default#itemnameidquery)
- [itemOrdersHistogram](../wiki/default#itemordershistogram)
- [itemOrdersHistogramQuery](../wiki/default#itemordershistogramquery)
- [myHistory](../wiki/default#myhistory)
- [myHistoryQuery](../wiki/default#myhistoryquery)
- [myListings](../wiki/default#mylistings)
- [myListingsQuery](../wiki/default#mylistingsquery)
- [priceHistory](../wiki/default#pricehistory)
- [priceHistoryQuery](../wiki/default#pricehistoryquery)
- [priceOverview](../wiki/default#priceoverview)
- [priceOverviewQuery](../wiki/default#priceoverviewquery)
- [search](../wiki/default#search)
- [searchQuery](../wiki/default#searchquery)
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

[SteamMarket.ts:43](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L43)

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

[SteamMarket.ts:630](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L630)

___

### buyOrderStatusQuery

▸ **buyOrderStatusQuery**(`appId`, `marketHashName`, `buyOrderId`): `Promise`<[`BuyOrderStatusResponse`](../wiki/BuyOrderStatusResponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |
| `buyOrderId` | `number` |

#### Returns

`Promise`<[`BuyOrderStatusResponse`](../wiki/BuyOrderStatusResponse)\>

#### Defined in

[SteamMarket.ts:611](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L611)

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

[SteamMarket.ts:664](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L664)

___

### cancelBuyOrderQuery

▸ **cancelBuyOrderQuery**(`buyOrderId`): `Promise`<``null``\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `buyOrderId` | `number` |

#### Returns

`Promise`<``null``\>

#### Defined in

[SteamMarket.ts:647](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L647)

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

[SteamMarket.ts:684](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L684)

___

### cancelSellOrderQuery

▸ **cancelSellOrderQuery**(`listingId`): `Promise`<[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `listingId` | `number` |

#### Returns

`Promise`<[]\>

#### Defined in

[SteamMarket.ts:668](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L668)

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

[SteamMarket.ts:569](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L569)

___

### createBuyOrderQuery

▸ **createBuyOrderQuery**(`appId`, `options`): `Promise`<[`CreateBuyOrderResponse`](../wiki/CreateBuyOrderResponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `options` | [`CreateBuyOrderOptions`](../wiki/CreateBuyOrderOptions) |

#### Returns

`Promise`<[`CreateBuyOrderResponse`](../wiki/CreateBuyOrderResponse)\>

#### Defined in

[SteamMarket.ts:546](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L546)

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

[SteamMarket.ts:599](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L599)

___

### createSellOrderQuery

▸ **createSellOrderQuery**(`appId`, `options`): `Promise`<[`CreateSellOrderResponse`](../wiki/CreateSellOrderResponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `options` | [`CreateSellOrderOptions`](../wiki/CreateSellOrderOptions) |

#### Returns

`Promise`<[`CreateSellOrderResponse`](../wiki/CreateSellOrderResponse)\>

#### Defined in

[SteamMarket.ts:578](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L578)

___

### getCookies

▸ **getCookies**(): `string`[]

#### Returns

`string`[]

#### Defined in

[SteamMarket.ts:198](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L198)

___

### getCountry

▸ **getCountry**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:218](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L218)

___

### getCurrency

▸ **getCurrency**(): [`ECurrencyCode`](../wiki/ECurrencyCode)

#### Returns

[`ECurrencyCode`](../wiki/ECurrencyCode)

#### Defined in

[SteamMarket.ts:206](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L206)

___

### getDigits

▸ **getDigits**(): `number`

#### Returns

`number`

#### Defined in

[SteamMarket.ts:210](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L210)

___

### getLanguage

▸ **getLanguage**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:222](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L222)

___

### getSessionId

▸ **getSessionId**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:202](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L202)

___

### getUnits

▸ **getUnits**(): `number`

#### Returns

`number`

#### Defined in

[SteamMarket.ts:214](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L214)

___

### getVanityURL

▸ **getVanityURL**(): `string`

#### Returns

`string`

#### Defined in

[SteamMarket.ts:226](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L226)

___

### itemNameId

▸ **itemNameId**(`appId`, `marketHashName`): `Promise`<`number`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |

#### Returns

`Promise`<`number`\>

#### Defined in

[SteamMarket.ts:309](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L309)

___

### itemNameIdQuery

▸ **itemNameIdQuery**(`appId`, `marketHashName`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

[SteamMarket.ts:298](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L298)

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

[SteamMarket.ts:347](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L347)

___

### itemOrdersHistogramQuery

▸ **itemOrdersHistogramQuery**(`appId`, `marketHashName`, `itemNameId`): `Promise`<[`ItemOrdersHistogramResponse`](../wiki/ItemOrdersHistogramResponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |
| `itemNameId` | `number` |

#### Returns

`Promise`<[`ItemOrdersHistogramResponse`](../wiki/ItemOrdersHistogramResponse)\>

#### Defined in

[SteamMarket.ts:325](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L325)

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

[SteamMarket.ts:500](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L500)

___

### myHistoryQuery

▸ **myHistoryQuery**(`start?`, `count?`): `Promise`<[`MyHistoryResponse`](../wiki/MyHistoryResponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | ``null`` \| `number` |
| `count?` | ``null`` \| `number` |

#### Returns

`Promise`<[`MyHistoryResponse`](../wiki/MyHistoryResponse)\>

#### Defined in

[SteamMarket.ts:483](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L483)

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

[SteamMarket.ts:457](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L457)

___

### myListingsQuery

▸ **myListingsQuery**(`start?`, `count?`): `Promise`<[`MyListingsResponse`](../wiki/MyListingsResponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | ``null`` \| `number` |
| `count?` | ``null`` \| `number` |

#### Returns

`Promise`<[`MyListingsResponse`](../wiki/MyListingsResponse)\>

#### Defined in

[SteamMarket.ts:440](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L440)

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

[SteamMarket.ts:425](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L425)

___

### priceHistoryQuery

▸ **priceHistoryQuery**(`appId`, `marketHashName`): `Promise`<[`PriceHistoryResponse`](../wiki/PriceHistoryResponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |

#### Returns

`Promise`<[`PriceHistoryResponse`](../wiki/PriceHistoryResponse)\>

#### Defined in

[SteamMarket.ts:408](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L408)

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

[SteamMarket.ts:397](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L397)

___

### priceOverviewQuery

▸ **priceOverviewQuery**(`appId`, `marketHashName`): `Promise`<[`PriceOverviewResponse`](../wiki/PriceOverviewResponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `marketHashName` | `string` |

#### Returns

`Promise`<[`PriceOverviewResponse`](../wiki/PriceOverviewResponse)\>

#### Defined in

[SteamMarket.ts:380](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L380)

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

[SteamMarket.ts:254](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L254)

___

### searchQuery

▸ **searchQuery**(`appId`, `options?`): `Promise`<[`SearchResponse`](../wiki/SearchResponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `appId` | `number` |
| `options?` | ``null`` \| [`SearchOptions`](../wiki/SearchOptions) |

#### Returns

`Promise`<[`SearchResponse`](../wiki/SearchResponse)\>

#### Defined in

[SteamMarket.ts:230](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L230)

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

[SteamMarket.ts:160](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L160)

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

[SteamMarket.ts:183](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L183)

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

[SteamMarket.ts:171](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L171)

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

[SteamMarket.ts:194](https://github.com/vladislav-puzyrev/steam-market/blob/9a6fbaf/src/SteamMarket.ts#L194)
