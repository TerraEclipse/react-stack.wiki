```js
// te-campaigns/actions.js
export function fetchCampaign (id) {
  return {
    type: CONSTANT,
    payload: {
      id: ''
    },
    async: (api, dispatch, getState) => {
      return api.fetchCampaign(id)
    }
  }
}

// te-campaigns/api-rest.js
export function fetchCampaign (id) {
  this._getJSON(`/api/campaigns/${id}`)
}

// te-campaigns/api-ws.js
export function fetchCampaign (id) {
  this.send('api:campaigns:get', id)
}

// te-campaigns/collections/campaigns


// te-app
import * as campaignApi from '@terraeclipse/redux-campaigns'

createAPI([
  campaignApi
])
```
