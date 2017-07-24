# Routes
>* [`/api/campaigns`](#apicampaigns)
>   * [`GET`](#get)
>* [`/api/campaigns/:campaign`](#apicampaignscampaign)
>   * [`GET`](#get-1)
>   * [`PUT`](#put)
>   * [`DELETE`](#del)
>* [`/api/campaigns/:campaign/players`](#apicampaignscampaignplayers)
>   * [`GET`](#get-2)
>* [`/api/campaigns/:campaign/players/:player`](#apicampaignscampaignplayersplayer)
>   * [`GET`](#get-3)
>   * [`PUT`](#put-1)
>   * [`DELETE`](#del-1)

## `/api/campaigns`
### GET
* Get the list of all campaigns
* Request format:
  ```
  ```
* Response format:  
  ```
  [
    {
      "id": 1,
      "name": "Campaign 1",
      "descr": "Curse of Strahd"
    },
    {
      "id": 2,
      "name": "Campaign 2",
      "descr": "Lost Mines of Phandelver"
    },
    ...
  ]
  ```

## `/api/campaigns/:campaign`
### GET
* Get one campaign by name
* Request format:
  ```
  ```
* Response format:  
  ```
  {
    "id": 1,
    "name": "Campaign 1",
    "descr": "Curse of Strahd"
  }
  ```
### PUT
* Request format:
  ```
  ```
* Response format:  
  ```
  ```
### DELETE
* Request format:
  ```
  ```
* Response format:  
  ```
  ```

## `/api/campaigns/:campaign/players`
### GET
* Request format:
  ```
  ```
* Response format:  
  ```
  ```

## `/api/campaigns/:campaign/players/:player`
### GET
* Request format:
  ```
  ```
* Response format:  
  ```
  {
    "id": 1,
    "campaign": 1,
    "name": "Player name",
    "race": "Elf",
    ...
    "class": "Sorcerer"
  }
  ```
### PUT
* Request format:
  ```
  ```
* Response format:  
  ```
  ```
### DELETE
* Request format:
  ```
  ```
* Response format:  
  ```
  ```