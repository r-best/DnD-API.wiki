# Routes
>* [`/api/campaigns`](#apicampaigns)
>   * [`GET`](#get)
>* [`/api/campaigns/:campaign`](#apicampaignscampaign)
>   * [`GET`](#get-1)
>   * [`PUT`](#put)
>   * [`DELETE`](#delete)
>* [`/api/campaigns/:campaign/players`](#apicampaignscampaignplayers)
>   * [`GET`](#get-2)
>* [`/api/campaigns/:campaign/players/:player`](#apicampaignscampaignplayersplayer)
>   * [`GET`](#get-3)
>   * [`PUT`](#put-1)
>   * [`DELETE`](#delete-1)

## `/api/campaigns`
### GET
* **Description:** Get the list of all campaigns
  
  **Response body:**  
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
* **Description:** Get one campaign by name
  
  **Response body**:  
  ```
  {
    "id": 1,
    "name": "Campaign 1",
    "descr": "Curse of Strahd"
  }
  ```
### PUT
* **Description:**
  
  **Response body**:  
  ```
  ```
### DELETE
* **Description:**
  
  **Response body**:  
  ```
  ```

## `/api/campaigns/:campaign/players`
### GET
* **Description:**
  
  **Response body**:  
  ```
  ```

## `/api/campaigns/:campaign/players/:player`
### GET
* **Description:**
  
  **Response body**:  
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
* **Description:**
  
  **Response body**:  
  ```
  ```
### DELETE
* **Description:**
  
  **Response body**:  
  ```
  ```