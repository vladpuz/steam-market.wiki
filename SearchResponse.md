# Interface: SearchResponse

## Table of contents

### Properties

- [pagesize](../wiki/SearchResponse#pagesize)
- [results](../wiki/SearchResponse#results)
- [searchdata](../wiki/SearchResponse#searchdata)
- [start](../wiki/SearchResponse#start)
- [success](../wiki/SearchResponse#success)
- [total\_count](../wiki/SearchResponse#total_count)

## Properties

### pagesize

• **pagesize**: `number`

#### Defined in

[types/SearchResponse.ts:4](https://github.com/vladislav-puzyrev/steam-market/blob/3d65613/src/types/SearchResponse.ts#L4)

___

### results

• **results**: { `app_icon`: `string` ; `app_name`: `string` ; `asset_description`: { `appid`: `number` ; `background_color`: `string` ; `classid`: `string` ; `commodity`: `number` ; `icon_url`: `string` ; `instanceid`: `string` ; `market_hash_name`: `string` ; `market_name`: `string` ; `name`: `string` ; `name_color`: `string` ; `tradable`: `number` ; `type`: `string`  } ; `hash_name`: `string` ; `name`: `string` ; `sale_price_text`: `string` ; `sell_listings`: `number` ; `sell_price`: `number` ; `sell_price_text`: `string`  }[]

#### Defined in

[types/SearchResponse.ts:14](https://github.com/vladislav-puzyrev/steam-market/blob/3d65613/src/types/SearchResponse.ts#L14)

___

### searchdata

• **searchdata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `class_prefix` | `string` |
| `pagesize` | `number` |
| `prefix` | `string` |
| `query` | `string` |
| `search_descriptions` | `boolean` |
| `total_count` | `number` |

#### Defined in

[types/SearchResponse.ts:6](https://github.com/vladislav-puzyrev/steam-market/blob/3d65613/src/types/SearchResponse.ts#L6)

___

### start

• **start**: `number`

#### Defined in

[types/SearchResponse.ts:3](https://github.com/vladislav-puzyrev/steam-market/blob/3d65613/src/types/SearchResponse.ts#L3)

___

### success

• **success**: `boolean`

#### Defined in

[types/SearchResponse.ts:2](https://github.com/vladislav-puzyrev/steam-market/blob/3d65613/src/types/SearchResponse.ts#L2)

___

### total\_count

• **total\_count**: `number`

#### Defined in

[types/SearchResponse.ts:5](https://github.com/vladislav-puzyrev/steam-market/blob/3d65613/src/types/SearchResponse.ts#L5)
