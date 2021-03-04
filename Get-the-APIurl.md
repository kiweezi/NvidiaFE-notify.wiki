To get the APIurl for the Nvidia FE cards, you can do the following:

## Select your cards
1. Go to Nvidia's [product page](https://shop.nvidia.com/en-gb/geforce/store/?page=1&limit=9&locale=en-gb).
2. In the search box, input `Nvidia` and search, this will narrow the cards down to only Founders Edition.
3. On the left sidebar, under GPU, check the boxes next to the card(s) you want to be notified for.

![As shown here](https://github.com/kiweezi/NvidiaFE-notify/wiki/media/Cards.png)


## Get the url
1. Press F12, this should open developer tools in either chrome or firefox.
2. Click on the 'Network' tab on the developer tools.
3. Refresh the page, while watching the 'Network' tab.
4. Search for a result with method `GET` and domain `api.nvidia.partners` in one of the items that appears in that tab. (You can use the 'Filter URLs' feature to narrow your search. Clicking the 'XHR' option can also narrow things down.)
5. Copy the URL from the result.

![As shown here](https://github.com/kiweezi/NvidiaFE-notify/wiki/media/URL.png)