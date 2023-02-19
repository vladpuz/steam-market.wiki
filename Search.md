# Interface: Search

## Table of contents

### Properties

- [\_data](../wiki/Search#_data)
- [pageSize](../wiki/Search#pagesize)
- [results](../wiki/Search#results)
- [searchData](../wiki/Search#searchdata)
- [start](../wiki/Search#start)
- [success](../wiki/Search#success)
- [totalCount](../wiki/Search#totalcount)

## Properties

### \_data

• **\_data**: [`SearchResponse`](../wiki/SearchResponse)

#### Defined in

[types/Search.ts:4](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/types/Search.ts#L4)

___

### pageSize

• **pageSize**: `number`

#### Defined in

[types/Search.ts:7](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/types/Search.ts#L7)

___

### results

• **results**: { `appIcon`: `string` ; `appName`: `string` ; `assetDescription`: { `appId`: `number` ; `backgroundColor`: `string` ; `classId`: `string` ; `commodity`: `boolean` ; `iconUrl`: `string` ; `instanceId`: `string` ; `marketHashName`: `string` ; `marketName`: `string` ; `name`: `string` ; `nameColor`: `string` ; `tradable`: `boolean` ; `type`: `string`  } ; `hashName`: `string` ; `name`: `string` ; `salePriceText`: `string` ; `sellListings`: `number` ; `sellPrice`: `number` ; `sellPriceText`: `string`  }[]

#### Defined in

[types/Search.ts:17](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/types/Search.ts#L17)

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

[types/Search.ts:9](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/types/Search.ts#L9)

___

### start

• **start**: `number`

#### Defined in

[types/Search.ts:6](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/types/Search.ts#L6)

___

### success

• **success**: `boolean`

#### Defined in

[types/Search.ts:5](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/types/Search.ts#L5)

___

### totalCount

• **totalCount**: `number`

#### Defined in

[types/Search.ts:8](https://github.com/vladislav-puzyrev/steam-market/blob/2c88474/src/types/Search.ts#L8)
