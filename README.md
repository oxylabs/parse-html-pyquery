# How to Parse HTML with PyQuery: Python Tutorial

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

In this article, we will learn how to write a web scraper in Python using the PyQuery Library. We will first explore the basics and after that, we will also do a comparison of PyQuery with Beautifulsoup. So, let’s get started.

- [What is PyQuery?](#what-is-pyquery)
- [How to install PyQuery](#how-to-install-pyquery)
- [Parsing DOM](#parsing-dom)
- [PyQuery vs BeautifulSoup](#pyquery-vs-beautifulsoup)
- [Conclusion](#conclusion)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is PyQuery?

PyQuery is a Python library that allows you to manipulate and extract data from HTML and XML documents. It provides a jQuery-like syntax and API, making it easy to work with web content in Python.

Like jQuery, PyQuery allows you to select elements from an HTML or XML document using CSS selectors, and then manipulate or extract data from those elements. You can use PyQuery to parse and manipulate HTML and XML documents, scrape web pages, and extract data from web APIs.

## How to install PyQuery

To install PyQuery, you will need to have Python installed on your machine. If you don't have Python installed, you can download and install it from the official Python website.

Once you have Python installed, you can download and install the PyQuery library using pip. To do this, open a terminal or command prompt and type the following command:

```bash
python -m pip install pyquery
```

This will install pyquery with all the necessary dependencies. If you get any errors, check out the official pyquery documentation 

## Parsing DOM

Let’s write our first scraper using PyQuery. We will use the requests module to fetch the website and parse it using PyQuery Module. Let’s go ahead and import the necessary libraries:

```python
import requests
from pyquery import PyQuery as pq
 
Now, let's fetch the website: https://example.com and grab the title using pyquery.

r = requests.get("https://example.com")
doc = pq(r.content)
print(doc("title").text())
```

Now, if we run this code, it will print the title of the website. Notice, we are using the get method to grab the website content. And, then using the PyQuery class we parsed the whole content and stored it in the doc object. We then use the CSS selector to parse and display the title text using the title tag as a CSS selector.

### Extract Multiple Elements Using CSS Selector

Next, we will extract multiple elements using the CSS Selector. We will use the https://books.toscrape.com website. PyQuery has built-in support to extract HTML from URL let’s also leverage it for the next example:

```python
from pyquery import PyQuery as pq
doc = pq(url="https://books.toscrape.com")
for link in doc("h3>a"):
   print(link.text, link.attrib["href"])
```

We are using CSS Selector to grab all the links inside the H3 tags. And, then using a for loop we are printing the text and URL of those links.  Depending on the number of elements the CSS selector will return one or more elements.
To access the element properties we use the attrib object. The syntax is the same as the python dictionary. So, we simply pass the “href” as a key and it returns the URL of the element.

### Removing Elements

Sometimes we might need to remove unwanted elements from the DOM. PyQuery has a method called remove() which can be used for this purpose. Let’s say we want to get rid of all the icons from the above example. We can do it by adding a few lines of code like below:

```python
from pyquery import PyQuery as pq
doc = pq(url="https://books.toscrape.com")
doc("i").remove()
print(doc)
```

Once, we run this code it will remove all the icons from the doc.

## PyQuery vs BeautifulSoup

Both PyQuery and Beautiful Soup are great Python libraries for working with HTML and XML documents with tools for parsing, traversing, and manipulating HTML and XML documents, as well as extracting data from web pages and APIs.

One key difference between PyQuery and Beautiful Soup is the syntax and API that they use. PyQuery is designed to have a syntax and API similar to jQuery, a popular JavaScript library for working with HTML and DOM elements. If you are familiar with jQuery, you should be able to pick up PyQuery quickly. Beautiful Soup, on the other hand, has a different syntax and API that is more similar to the ElementTree library in Python's standard library. If you are familiar with ElementTree, you may find Beautiful Soup easier to use. Also, Beautifulsoup supports HTML sanitization which is handy if you are trying to scrape a website with broken HTML. Beautifulsoup is more feature riched when it comes to built-in functions, however, being lightweight PyQuery can do things much faster than beautifulsoup.

Ultimately, the choice between PyQuery and Beautiful Soup will depend on your specific needs and preferences either one can be a good choice for working with HTML and XML documents in Python.

<table>
<thead> 
<tr>
<th> </th>
<th>PyQuery </th>
<th>BeautifulSoup</th>
</tr>
</thead>
<tbody>
<tr>
<td>Syntax and API</td>
<td>JQuery Like </td>
<td>ElementTree like </td>
</tr>
<tr>
<td>Performance</td>
<td>Fast</td>
<td>Good</td>
</tr>
<tr>
<td>Support Multiple Parsers</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Unicode Support</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>HTML Sanitization</td>
<td>No</td>
<td>Yes</td>
</tr>
<tr>
<td>Multiple Language support</td>
<td>No</td>
<td>Yes</td>
</tr>
</tbody>
</table>

## Conclusion

In conclusion, PyQuery is an easy-to-use Python library for working with HTML and XML documents. Its jQuery-like syntax and API make it easy to parse, traverse, and manipulate HTML and XML documents, and extract data.

While PyQuery is a powerful tool, it is not the only option available for working with HTML and XML documents in Python. Beautiful Soup is another popular library that offers a different syntax and API and is suitable for different use cases. Ultimately, the choice between PyQuery and Beautiful Soup will depend on your specific needs and preferences.

In this article, we have introduced PyQuery and its capabilities, provided examples of how to use it, and compared it to Beautiful Soup. We hope that this information has been useful and that you are now better equipped to work with HTML and XML documents using PyQuery in your own projects.

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Loading a document | HTML handed to `PyQuery` from a string, a file or a URL |
| CSS selection | Elements picked out with the same selectors jQuery uses |
| Reading values | Text, attributes and inner HTML pulled from the selected nodes |
| Multiple matches | Iterating over a selection to collect every matching element |
| Modifying the DOM | Nodes removed or altered before the document is read |
| Library comparison | PyQuery set against Beautiful Soup on syntax, speed and features |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Is PyQuery a scraper?

No — it is a parser. PyQuery takes HTML you already have and lets you query it; fetching the page is a separate job for `requests`, a browser, or [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&groupid=877). It can load a URL directly as a convenience, but that is a thin wrapper and gives you no control over headers, retries or proxies.

### PyQuery or Beautiful Soup?

PyQuery if you already think in jQuery selectors and want chained operations; Beautiful Soup if you prefer a Pythonic API and need its tolerance for badly broken markup. Both use `lxml` under the hood, so raw parsing speed is similar. The comparison section above sets them side by side.

### Does PyQuery support XPath?

Not directly — its interface is CSS selectors. Because it is built on `lxml`, you can reach the underlying element tree and run XPath there when a query is easier to express that way.

### Can it parse XML as well as HTML?

Yes, with the parser set explicitly to `xml`. For XML-specific work such as namespaces, see [how to parse XML in Python](https://github.com/oxylabs/how-to-parse-xml-in-python).

### What about pages that need JavaScript?

PyQuery parses whatever markup you give it, so a page whose content is built in the browser will parse to nothing useful. Render it first — with a browser automation tool, or by letting [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&groupid=877) return the finished HTML.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&groupid=877)
- [PyQuery on PyPI](https://pypi.org/project/pyquery/) — the library's own documentation
- [Beautiful Soup parsing](https://github.com/oxylabs/beautiful-soup-parsing-tutorial) and [lxml](https://github.com/oxylabs/lxml-tutorial) — the alternatives compared above
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=parse-html-pyquery&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
