# n8n-nodes-hasdata

This is an n8n community node. It lets you use [HasData](https://hasdata.com) in your n8n workflows.

HasData is a web scraping API for high-volume structured data, with [ready APIs for more than 30 sources](https://hasdata.com/apis/?utm_source=github&utm_medium=syndication&utm_campaign=n8n-nodes-hasdata&utm_content=readme-link) under one key. Each operation of the node calls one of those APIs with the key you save in n8n credentials.

[Get an API key](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=n8n-nodes-hasdata&utm_content=readme-link) · [API documentation](https://docs.hasdata.com/quickstart?utm_source=github&utm_medium=syndication&utm_campaign=n8n-nodes-hasdata&utm_content=readme-link)

[Installation](#installation)  
[Operations](#operations)  
[Credentials](#credentials)  
[Compatibility](#compatibility)  
[Resources](#resources)  

## Installation

Follow the [installation guide](https://docs.n8n.io/integrations/community-nodes/installation/) in the n8n community nodes documentation.

## Operations

This node supports a wide range of web scraping operations across various platforms:

* **Google SERP**: Get search results, light results, shopping, news, short videos, events, AI mode, and AI overview.
* **Google Maps**: Search for places, get place details, photos, reviews, and contributor reviews.
* **Amazon**: Search products and get product details.
* **Web Scraping**: Scrape any web page with customizable parameters (JS rendering, premium proxies, etc.).
* **Social Media**: Instagram (profile).
* **Real Estate**: Zillow, Redfin.
* **Jobs**: Indeed, Glassdoor.
* **Business Directories**: Yellow Pages, Yelp.
* **E-commerce**: Shopify.
* **Other**: Google Images, Google Travel, Google Trends, Bing Search, Airbnb.

## Credentials

To use this node, you'll need a **HasData API Key**.

1.  Sign up for an account at [HasData](https://hasdata.com).
2.  Go to your [Dashboard](https://app.hasdata.com) to find your API Key.
3.  In n8n, add a new credential of type **HasData API** and paste your key.

## Compatibility

- Minimum n8n version: 1.0.0
- Tested against n8n version: 1.0.0+

## Resources

* [n8n community nodes documentation](https://docs.n8n.io/integrations/#community-nodes)
* [HasData API Documentation](https://docs.hasdata.com)
* [HasData Homepage](https://hasdata.com)
