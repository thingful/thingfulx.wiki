A Thingful fetcher is a little Golang application that can retrieve and parse data from a remote data provider, which could be an API, a document to download or and HTML page to scrape.
The fetcher must be able to fulfil any authentication requirements and return back a slice of parsed Thing instances extracted from that data source.

The main tasks of the fetcher are:

1) to describe the upstream data provider that will be indexed.

2) to return a slice of strings containing the minimum set of URLS that should be indexed for this host.

3) to get and parse data from an individual data provider source, and return a slice of Thing objects extracted from that source.

To accomplish the above tasks a thingfulx.Fetcher must implement the `thingfulx.Fetcher` interface defined by the `thingfulx` library. This interface is agnostic in terms of protocol so an implementing class is free to perform whatever steps required to get the data. The thingfulx interface consists of the following methods:
- Provider() *Provider
- URLS(thingfulx.Client, delay time.Duration) ([]string, error)
- Fetch(url string, client thingfulx.Client, timeProvider TimeProvider) ([]Thing, error).

Please note that these functionalities work independently for each other.
The fetcher it is not expected to feed the Fetch method with URLs as this will be managed by Pomelo, our main application. 
The three methods are discussed in more details below.

## Before getting started
Ensure the data provider will allow third parties web crawlers to inspect their dataset.
In order to do so you must ensure the `robots.txt` file does not disallow our agent `Pomelo` from inspecting a website.
A common way for `robots.txt` files to stop web crawlers is to include the following rule:

```
User-agent: *
Disallow: /
```
You can check the `robots.txt` file using this [free online tool](https://en.onpage.org/free-tools/robots-txt/).

## Getting started
The easiest way to start writing a fetcher is to clone the existing template that will provide a scaffolding for the fetcher that you will build.
Run `git clone git@bitbucket.org:thingful/template.git` to get a copy of the `thingfulx.Fetcher` template.

Rename the template folder according to your package name (see _Choose a package name_ chapter below for more info).

We like to use [Glide](https://github.com/Masterminds/glide) for managing dependencies. The Glide github page provides information about how to install it and use it. Once it is installed run `glide up` to install the necessary packages.

## A real world example
If you want to see a real example clone our `Open Notify` fetcher that retrieves the current location of the International Space Station (ISS).

Feel free to play and experiment with it in order to get a better understanding of how a fetcher works. 

To clone the project run `git@bitbucket.org:thingful/opennotify-public.git`

## Folder structure
The template folder structure contains the following files:
- **README.md** : a brief description of the project written in markup language. The README file should at least contain the name of the fetcher and the data provider.
- **fetcher.go** : the main file that implements the fetcher's functionalities.
- **fetcher_test.go** : a set of tests to ensure the fetcher's functionalities work as intended.
- **Makefile** : a [make file](http://www.gnu.org/software/make/manual/make.html) providing a set of shortcuts that simplifies the way you interact with the package. 
Run `make help` for a full list of available commands.
- **glide.lock** and **glide.yaml** : glide files that track the dependencies required by the fetcher and their version. Please do not edit or delete these files.
- **.gitignore** : a list of files that should not be included with the repository.
- **data folder**: a folder containing dummy data (usually formatted as .json or .xml) used for testing purposes. This data should represent a sample response from the data provider. We recommend to use at least a good response sample and a bad (or truncated) response to test against in order to verify that the fetcher can handle both scenarios. Feel free to add more data samples as you feel necessary.

The provided folder structure is a meant to be used as a starting point while developing your fetcher.
In most cases the files provided are enough to contain the whole fetcher codebase. When dealing with particularly complex datasets it may become necessary to add more files in order to keep the project well organized.

## Choose a package name
Package names must be lowercase and should include the data provider name if possible. For instance if the data provider is called <traffic monitor> and the dataset that will be index is about <traffic in London> a good package name could be <trafficmonitorlondon>. 
Don't forget to change package names in all files to use your package name.

See [the official documentation](https://golang.org/doc/code.html#PackageNames) for more details about packages.


## Declaring constants
Constant declaration must happen at the top of the file, after the `import` statement.
Please use uppercase when declaring them. Good candidates for constants are the provider name, the base url that will be queried or any API endpoints, metatdata associated with the fetcher etc.

```
const (
	// MYCONSTANT is a constant I am about to declare
	MYCONSTANT = "Foo Bar"

	// PROVIDER is the upstream data provider
	PROVIDER = "traffic monitor"
)
```

See [this example](https://tour.golang.org/basics/15) for more details.

## Declaring variables
If variables are needed by the script and the are quite long to define include them at the top of the file, after the constants block. Good variable candidates are maps that assign a literal value to a symbol.

```
var (
	// engineType maps engine type acronym to its full representation
	engineType = map[string]string{
		"CE": "combustion engine",
		"ED": "electric engine",
	}
)
```
See [this example](https://tour.golang.org/basics/10) for more details.


## Declaring structs for parsing incoming data
Whether the incoming data is JSON, XML or CSV declare the stuct(s) needed to parse it after the constants block.

```
type vehicle struct {
	Address       string    `json:"address"`
	Location      []float64 `json:"coordinates"`
	Fuel          int       `json:"fuel"`
```

See [here](https://www.golang-book.com/books/intro/9) for more details about structs and interfaces.

## Declaring the fetcher struct
Define your fetcher struct type which must contain the <provider> property and can contain any extra information needed by the fetcher when querying the upstream data provider (e.g. API key, accessToken, clientID, clientSecret etc.) Make sure to keep private (IE lowercase) any property that stores confidential data.

```
type fetcher struct {
	BaseURL     *url.URL
	consumerkey string
	provider    *thingfulx.Provider
}
```

## Implementing the NewFetcher constructor
Use the `NewFetcher` function to load any required config values from namespaced environment variables and instantiate a new fetcher type.

```
func NewFetcher() (thingfulx.Fetcher, error) {
	webPage, _ := url.Parse(PROVIDER)

	// build provider object
	provider := &thingfulx.Provider{
		Name:        "providerName",
		UID:         "providerName",
		Description: "provider is a trafficmonitoring service services",
		Webpage:     webPage,
	}

	return &fetcher{
		provider:    provider,
	}, nil
}
```

## Instantiate the provider object
Instantiate the Provider object that describes the upstream data provider.

```
func (f fetcher) Provider() *thingfulx.Provider {
	return f.provider
}
```

## Implementing the fetcher URLS method
This method must returns the minimum set of URLs required to fully index this data provider.
The list of URLs returned will be be used by Thingful to retrieve data about a single data instance.

```
func (f fetcher) URLS(client thingfulx.Client, delay time.Duration) ([]string, error) {
	return []string{"http://www.traffic-monitor.com"}, nil
}
```

## Implementing the fetcher `Fetch` method
This method is responsible for fetching an individual resource from the upstream provider. It must return slices of `thingfulx.Thing` containing all the necessary attributes.

```
func (f fetcher) Fetch(url string, client *http.Client, timeProvider thingfulx.TimeProvider) ([]thingfulx.Thing, error) {
	
	... start pseudocode ...

	// make a request
	req, _ := http.NewRequest("GET", url, nil) 

	// read the response
	bytes, _ := ioutil.ReadAll(resp.Body)

	// parse the response and extract vehicle data
	reader := bytes.NewReader(dataBytes)
	json.NewDecoder(reader).Decode(&vehicle)

        // create slices of thingfulx Thing
        things := []thingfulx.Thing{}

	// build a new thingfulx Thing
	thing := thingfulx.Thing{
		Title: "foo"
		Description: "bar"
		...
	}
        
        // add thing to things
        things = append(things, thing)

	// return slices of thing
	return things, nil

	... end pseudocode ...
}
```

## Test as much as you can
Testing is important and good test coverage is an essential part of writing a Thingful fetcher.
The following methods should be tested if possible:
- NewFetcher function
- fetcher.URLS
- fetcher.Provider
- fetch a valid source
- fetch error response(s)

See [the official documentation](https://golang.org/doc/code.html#Testing) for more details about testing.

## General notes

### Comment what you do
Writing comments makes your code more understandable and will help the Thingful team to understand what your code does.
Don't hesitate to write meaningful comments in order to document what you are doing. 

### Installing 3d parties packages
Using 3rd parties packages is allowed where necessary. Please use the `glide get <package name>` command to install them.
Refer to the [glide documentation](https://github.com/Masterminds/glide) for more info. 

### Ensure your code is valid and beautiful.
Run `go test` - or `make test` if you are using the Makefile - and `gometalinter` before shipping to ensure your code is valid and follows best practices. You can check test coverage running `go tool cover -html=coverage.out` or `make html` which will also generate an HTML presentation of the source code decorated with coverage information.
Running `go fmt` to format your code is strongly recommended too.

### Have fun
Enjoy coding and pat yourself on the back after you have completed a Thingful fetcher!