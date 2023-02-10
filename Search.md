# Interface: Search

## Table of contents

### Properties

- [pageSize](../wiki/Search#pagesize)
- [results](../wiki/Search#results)
- [searchData](../wiki/Search#searchdata)
- [start](../wiki/Search#start)
- [success](../wiki/Search#success)
- [totalCount](../wiki/Search#totalcount)

## Properties

### pageSize

• **pageSize**: `number`

#### Defined in

[types/Search.ts:4](https://github.com/vladislav-puzyrev/steam-market/blob/5ae6091/src/types/Search.ts#L4)

___

### results

• **results**: { `appIcon`: `string` ; `appName`: `string` ; `assetDescription`: { `appId`: `number` ; `backgroundColor`: `string` ; `classId`: `string` ; `commodity`: `boolean` ; `iconUrl`: `string` ; `instanceId`: `string` ; `marketHashName`: `string` ; `marketName`: `string` ; `name`: `string` ; `nameColor`: `string` ; `tradable`: `boolean` ; `type`: `string`  } ; `hashName`: `string` ; `name`: `string` ; `salePriceText`: `string` ; `sellListings`: `number` ; `sellPrice`: `number` ; `sellPriceText`: `string`  }[]

#### Defined in

[types/Search.ts:14](https://github.com/vladislav-puzyrev/steam-market/blob/5ae6091/src/types/Search.ts#L14)

___

### searchData

• **searchData**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `classPrefix` | `string` |
| `pageSize` | `number` |
| `prefix` | `string` |
| `query` | `string` |
| `searchDescriptions` | `boolean` |
| `totalCount` | `number` |

#### Defined in

[types/Search.ts:6](https://github.com/vladislav-puzyrev/steam-market/blob/5ae6091/src/types/Search.ts#L6)

___

### start

• **start**: `number`

#### Defined in

[types/Search.ts:3](https://github.com/vladislav-puzyrev/steam-market/blob/5ae6091/src/types/Search.ts#L3)

___

### success

• **success**: `boolean`

#### Defined in

[types/Search.ts:2](https://github.com/vladislav-puzyrev/steam-market/blob/5ae6091/src/types/Search.ts#L2)

___

### totalCount

• **totalCount**: `number`

#### Defined in

[types/Search.ts:5](https://github.com/vladislav-puzyrev/steam-market/blob/5ae6091/src/types/Search.ts#L5)
