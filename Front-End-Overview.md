Each page on frogtown has an associated folder in the ["src/views"](https://github.com/ToyDragon/frogtown2020/tree/master/src/views) directory, that contains a "behavior.ts" and a "handler.ts" file. The behavior is loaded on the client, and is responsible for controlling the UI of the page. For an example, check out the [behavior for the settings page](https://github.com/ToyDragon/frogtown2020/blob/master/src/views/settings/behavior.tsx), which listens to evens on UI elements and makes corresponding requests to the server. This is in contrast the handler.ts file which runs on the server, and is responsible for providing any special server side behavior required for a view. For example the [settings handler.ts file](https://github.com/ToyDragon/frogtown2020/blob/master/src/views/settings/handler.ts) exposes endpoints for changing the user's name, preferred back URL, and so on.

Each "view" also has a corresponding [EJS](https://ejs.co/) file (which is one of the many [various available HTML template engines](https://expressjs.com/en/resources/template-engines.html)), located in the ["views/pages"](https://github.com/ToyDragon/frogtown2020/tree/master/views/pages) directory. Most views start with `<%- include("../partials/page_header") %>` and end with `<%- include("../partials/page_footer") %>`, which provide the page toolbar, as well as hook up the behavior and styles. For an example you can check out the [help](https://github.com/ToyDragon/frogtown2020/blob/master/views/pages/help.ejs) EJS file. Along with that there is a corresponding css file in the ["static/styles"](https://github.com/ToyDragon/frogtown2020/tree/master/static/styles) directory, with the naming scheme "VIEWNAME_styles.css". 

For each view, an entry is required in the ["src/server/view_data.ts"](https://github.com/ToyDragon/frogtown2020/blob/master/src/server/view_data.ts) file.

#### Front end feature: IncludedData

Many views require additional data to be loaded before they can be used, the IncludedData feature is meant to provide that data along with the initial page request. For example, the list of decks owned by the active user is needed to render the "My Decks" dropdown. Since the toolbar is shown on every page, this IndludedData entry is added to all pages by default in the [view handler](https://github.com/ToyDragon/frogtown2020/blob/bc2fda1e79e3aa60130c36e09175f093d5296dc8/src/server/handler_views.ts#L41). The object specifies a name for the data, "decks" in this case, as well as an async function that retrieves the data. When the client makes a request for a view, all "IncludedData"s are [retrieved and packaged into the response](https://github.com/ToyDragon/frogtown2020/blob/bc2fda1e79e3aa60130c36e09175f093d5296dc8/src/server/handler_views.ts#L116). The default EJS header then [injects the included data](https://github.com/ToyDragon/frogtown2020/blob/bc2fda1e79e3aa60130c36e09175f093d5296dc8/views/partials/header.ejs#L3) into a window level variable accessible to the view. Views that use the "IncludedData" feature specify an [interface type parameter](https://github.com/ToyDragon/frogtown2020/blob/bc2fda1e79e3aa60130c36e09175f093d5296dc8/src/views/deckviewer/behavior.tsx#L26), and can then access the data with [this.getIncludedData()](https://github.com/ToyDragon/frogtown2020/blob/bc2fda1e79e3aa60130c36e09175f093d5296dc8/src/views/deckviewer/behavior.tsx#L43).

The main benefit of this feature is that you don't have to contend with the large number of images that are loaded when viewing a deck or a card search, you can guarantee you're data is loaded immediately.

#### Front end feature: tts export
Exporting to TTS is relatively simple, it involves converting a list of cards into a JSON object that tabletop simulator will recognize. The code for this lives in [src/views/shared/client/exporter](https://github.com/ToyDragon/frogtown2020/tree/bc2fda1e79e3aa60130c36e09175f093d5296dc8/src/views/shared/client/exporter). Most of the logic for this feature lives in [exporter.ts](https://github.com/ToyDragon/frogtown2020/blob/bc2fda1e79e3aa60130c36e09175f093d5296dc8/src/views/shared/client/exporter/exporter.ts), with the rest of that folder mostly loading relevant data and providing and interface for use from the deck viewer.

#### Front end feature: card renderers

Card renderers all live in the [views/shared/client/renderers](https://github.com/ToyDragon/frogtown2020/tree/master/src/views/shared/client/renderers) directory, and all extend from the [base_card_renderer.tsx](https://github.com/ToyDragon/frogtown2020/blob/bc2fda1e79e3aa60130c36e09175f093d5296dc8/src/views/shared/client/renderers/base_card_renderer.tsx). The base card renderer provides the common feature of splitting a list of cards into "groups", based on a selected grouping mode such as card color. Each renderer is responsible for taking that group information, and rendering it as HTML into the display area. The renderer is also responsible for dynamically loading card images into that HTML as the user navigates the page, by implementing the [UpdateDisplayedCards](https://github.com/ToyDragon/frogtown2020/blob/bc2fda1e79e3aa60130c36e09175f093d5296dc8/src/views/shared/client/renderers/card_renderer_grid.tsx#L135) function.

#### Front end feature: card filters

Card filters are notably "filters", they are not "search-like". The importance here is that they take the entire list of all cards, and filter that down to some smaller manageable list that can be displayed to the user. These live in the ["src/views/shared/client/cardfilters/"](https://github.com/ToyDragon/frogtown2020/tree/bc2fda1e79e3aa60130c36e09175f093d5296dc8/src/views/shared/client/cardfilters) folder. Each available filter is backed by a specific "data-map" which provides mappings between card IDs and values for that particular field. For example, take the "Name" filter is backed by the "IDToName" and the corresponding "NameToID" maps. These maps look something like the following:
```
//IDToName.js
{
  "015dff89-2996-49a1-b33a-f8a1159f384e": "Niv-Mizzet, the Firemind",
  "72fa42b9-7c89-4a79-b677-774ae540b02e": "Altar of the Brood",
  "1afa1475-797d-4cdc-93d6-e186c25e0bf5": "Goblin Mountaineer",
  "8754592a-2f9b-477c-a049-d9a3eed271e5": "Goblin Mountaineer",
}
//NameToID.js
{
  "Niv-Mizzet, the Firemind": ["015dff89-2996-49a1-b33a-f8a1159f384e"],
  "Altar of the Brood": ["72fa42b9-7c89-4a79-b677-774ae540b02e"],
  "Goblin-Mountaineer": [
    "02e7f54e-268d-4390-b9d7-3a815f1048b5",
    "8754592a-2f9b-477c-a049-d9a3eed271e5"
  ]
}
```

If the user enters "Fire" into the name filter, we can use these data maps to find which cards match. Combining filters efficiently requires two modes of operation, that in this project are called "Primary" and "Secondary" filters. The "Primary" filter is responsible for generating the initial list of cards that match the first filter, where "Secondary" filters are responsible for trimming out cards from an existing list that don't meet other filters. For example, consider the search: `Name contains: "Fire", color is: "blue"`. One of these filters will be chosen to be primary (in this case color), and one chosen to secondary. The primary filter will generate a list of cards using the "value-to-ID" map by simply copying the list for the filter value:
```
//ColorToID.js
{
  "U":[
    "0000cd57-91fe-411f-b798-646e965eec37",
    "0002ab72-834b-4c81-82b1-0d2760ea96b0",
    "000809e6-2dd5-41cc-a316-3edb4e40eb58",
    ...
  ],
  ...
}
```
Now that we have a list of all blue cards, we can use the "ID-to-value" map from the secondary filters (example with IDToName above) to restrict it.