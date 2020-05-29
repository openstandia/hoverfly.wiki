# XML Partial Matcher

## Motivation (Why we made it)

When mocking HTTP request with XML body, a matcher support partial matching is needed if we want to ignore some data like timestamp, or to match an auto generated string with a fixed pattern.

## Design

We add a matcher called `xmlpartial`, who can define the expected XML data with 3 kinds of expressions for the value in a node; that is, in XML node `<tag>expression</tag>`, `expression` can be one of the following three.

| Expression                    | Description                                |
| ----------------------------- | ------------------------------------------ |
| string                        | match exactly equal to given string        |
| `{{ignore}}`                  | match arbitrary value                      |
| `{{regex:RegularExpression}}` | match string with given regular expression |

※ The reserved keyword `ignore` and `regex` are case-sensitive.

```json
{
    "matcher" : "xmlpartial",
    "value" : "<xml><item>123<item><item>{{regex:^[A-Z]\\d{5}$}}</item><item>{{ignore}}</item></xml>"
}
```

If more than one kind of expression occurs in an list node of XML data, the matching process will loop on all nodes in the matcher, and in each round, pick one matched item from the actual data in HTTP request and mark it as consumed which can not be picked in the next rounds. If no matched item found in a round, the matching fails immediately. Otherwise, matching will succeed if all items matched.

Obviously, this matching process depends on the children's order of the given list node. Therefore, this matching rule is just for completeness of design and is not recommended to be used in practice unless the children of list node in XML data have a fixed order.

Here is an example to show the matching process.

<table>
<tr>
<td colspan="3">Round 1</td>
</tr>
<tr>
<td>

| Matcher                               | current |
| ------------------------------------- | ------- |
| `<list>`　                            | -       |
| <b>`<hoge>123</hoge>`</b>             | →       |
| `<hoge>{{regex:^[A-Z]\d{5}$}}</hoge>` |         |
| `<hoge>{{ignore}}</hoge>`             |         |
| `</list>`                             | -       |

</td>
<td></td>
<td>

| pick | HTTP request                          |
| ---- | ------------------------------------- |
| -    | `<list>`                              |
| ✖    | `<hoge>A12345</hoge>`                 |
| ✖    | `<hoge>here can be any string</hoge>` |
| ✔    | <del>`<hoge>123</hoge>`</del>         |
| -    | `</list>`                             |

</td>
</tr>
<tr>
<td colspan="3">Round 2</td>
</tr>
<tr>
<td>

| Matcher                                      | current |
| -------------------------------------------- | ------- |
| `<list>`　                                   | -       |
| `<hoge>123</hoge>`                           |         |
| <b>`<hoge>{{regex:^[A-Z]\d{5}$}}</hoge>`</b> | →       |
| `<hoge>{{ignore}}</hoge>`                    |         |
| `</list>`                                    | -       |

</td>
<td></td>
<td>

| pick | HTTP request                          |
| ---- | ------------------------------------- |
| -    | `<list>`                              |
| ✔    | <del>`<hoge>A12345</hoge>`</del>      |
|      | `<hoge>here can be any string</hoge>` |
|      | <del>`<hoge>123</hoge>`</del>         |
| -    | `</list>`                             |

</td>
</tr>
<tr>
<td colspan="3">Round 3</td>
</tr>
<tr>
<td>

| Matcher                               | current |
| ------------------------------------- | ------- |
| `<list>`　                            | -       |
| `<hoge>123</hoge>`                    |         |
| `<hoge>{{regex:^[A-Z]\d{5}$}}</hoge>` |         |
| <b>`<hoge>{{ignore}}</hoge>`</b>      | →       |
| `</list>`                             | -       |

</td>
<td></td>
<td>

| pick    | HTTP request                                     |
| ------- | ------------------------------------------------ |
| -       | `<list>`                                         |
| skipped | <del>`<hoge>A12345</hoge>`</del>                 |
| ✔       | <del>`<hoge>here can be any string</hoge>`</del> |
|         | <del>`<hoge>123</hoge>`</del>                    |
| -       | `</list>`                                        |

</td>
</tr>
</table>

Finally, items on both sides are consumed, and the matching of this list is succeeded.

If we change the children's order of `<list>` as below, the matching will fail.

<table>
<tr>
<td colspan="3">Round 1</td>
</tr>
<tr>
<td>

| Matcher                               | current |
| ------------------------------------- | ------- |
| `<list>`　                            | -       |
| <b>`<hoge>{{ignore}}</hoge>`</b>      | →       |
| `<hoge>123</hoge>`                    |         |
| `<hoge>{{regex:^[A-Z]\d{5}$}}</hoge>` |         |
| `</list>`                             | -       |

</td>
<td></td>
<td>

| pick | HTTP request                          |
| ---- | ------------------------------------- |
| -    | `<list>`                              |
| ✔    | <del>`<hoge>A12345</hoge>`</del>      |
|      | `<hoge>here can be any string</hoge>` |
|      | `<hoge>123</hoge>`                    |
| -    | `</list>`                             |

</td>
</tr>
<tr>
<td colspan="3">Round 2</td>
</tr>
<tr>
<td>

| Matcher                               | current |
| ------------------------------------- | ------- |
| `<list>`　                            | -       |
| `<hoge>{{ignore}}</hoge>`             |         |
| <b>`<hoge>123</hoge>`</b>             | →       |
| `<hoge>{{regex:^[A-Z]\d{5}$}}</hoge>` |         |
| `</list>`                             | -       |

</td>
<td></td>
<td>

| pick    | HTTP request                          |
| ------- | ------------------------------------- |
| -       | `<list>`                              |
| skipped | <del>`<hoge>A12345</hoge>`</del>      |
| ✖       | `<hoge>here can be any string</hoge>` |
| ✔       | <del>`<hoge>123</hoge>`</del>         |
| -       | `</list>`                             |

</td>
</tr>
<tr>
<td colspan="3">Round 3</td>
</tr>
<tr>
<td>

| Matcher                                      | current |
| -------------------------------------------- | ------- |
| `<list>`　                                   | -       |
| `<hoge>{{ignore}}</hoge>`                    |         |
| `<hoge>123</hoge>`                           |         |
| <b>`<hoge>{{regex:^[A-Z]\d{5}$}}</hoge>`</b> | →       |
| `</list>`                                    | -       |

</td>
<td></td>
<td>

| pick    | HTTP request                          |
| ------- | ------------------------------------- |
| -       | `<list>`                              |
| skipped | <del>`<hoge>A12345</hoge>`</del>      |
| ✖       | `<hoge>here can be any string</hoge>` |
| skipped | <del>`<hoge>123</hoge>`</del>         |
| -       | `</list>`                             |

</td>
</tr>
</table>

In the last round, there is no item found to match the given pattern (matcher expression) `<hoge>{{regex:^[A-Z]\d{5}$}}</hoge>`, which means the matching result of this list is failed.

## Example

<table>
<thead>
<td>No.</td>
<td>Matcher Expression</td>
<td>HTTP request</td>
<td>Result</td>
</thead>
<tbody>
<tr>
<td>1</td>
<td>

```xml
<xml>
 <hoge>123</hoge>
</xml>
```

</td>
<td>

```xml
<xml>
 <hoge>123</hoge>
</xml>
```

</td>

<td>✔</td>
</tr> 
<tr>
<td>2</td>
<td>

```xml
<xml>
  <hoge>{{ignore}}</hoge>
</xml>
```

</td>
<td>

```xml
<xml>
  <hoge>here can be any string</hoge>
</xml>
```

</td>
<td>✔</td>
</tr> 
<tr>
<td>3</td>
<td rowspan="2">

```xml
<xml>
 <hoge>{{regex:^[A-Z]\d{5}$}}</hoge>
</xml>
```

</td>
<td>

```xml
<xml>
 <hoge>A12345</hoge>
</xml>
```

</td>
<td>✔</td>
</tr> 
<tr>
<td>4</td>
 
<td>

```xml
<xml>
 <hoge>a123</hoge>
</xml>
```

</td>
<td>✖</td>
</tr> 
<tr>
<td>5</td>
<td rowspan="2">

```xml
<list>
 <hoge>123</hoge>
 <hoge>{{regex:^[A-Z]\d{5}$}}</hoge>
 <hoge>{{ignore}}</hoge>
</list>
```

</td>
<td>

```xml
<list>
  <hoge>123</hoge>
  <hoge>A12345</hoge>
  <hoge>here can be any string</hoge>
</list>
```

</td>
<td>✔</td>
</tr> 
<tr>
<td>6</td>

<td>

```xml
<list>
  <hoge>A12345</hoge>
  <hoge>here can be any string</hoge>
  <hoge>123</hoge>
</list>
```

</td>
<td>✔</td>
</tr> 
<tr>
<td>7</td>
<td>

```xml
<list>
 <hoge>{{ignore}}</hoge>
 <hoge>123</hoge>
 <hoge>{{regex:^[A-Z]\d{5}$}}</hoge>
</list>
```

</td>
<td>

```xml
<list>
  <hoge>123</hoge>
  <hoge>A12345</hoge>
  <hoge>here can be any string</hoge>
</list>
```

</td>
<td>✖</td>
</tr> 
</tbody>
</table>

## Implementation

We parse the XML data as a tree using `github.com/beevik/etree` and travel through all nodes to matching the them.

`xml_partial_match.go`

```go
package matchers

import (
	"regexp"

	. "github.com/beevik/etree"
)

var XmlPartial = "xmlpartial"

var ignoreExpr = regexp.MustCompile("^\\s*\\{\\{\\s*ignore\\s*\\}\\}\\s*$")
var regExpr = regexp.MustCompile("^\\s*\\{\\{\\s*regex:(.*)\\}\\}\\s*$")

func XmlPartialMatch(match interface{}, toMatch string) bool {
	matchString, ok := match.(string)
	if !ok {
		return false
	}

	// parse xml in mock data into dom tree
	expected := NewDocument()
	if err := expected.ReadFromString(matchString); err != nil {
		return false
	}

	// parse xml in actual request body into dom tree
	actual := NewDocument()
	if err := actual.ReadFromString(toMatch); err != nil {
		return false
	}

	// tree matching
	return compareTree(expected.Root(), actual.Root())
}

func compareTree(expected *Element, actual *Element) bool {
	// compare constructure
	// step 1. compare tag name
	if expected.Tag != actual.Tag {
		return false
	}
	// step 2. compare node content
	// case 1: leaf
	if isLeaf(expected) {
		// compare text content
		return compareValue(expected.Text(), actual.Text())
	}
	// case 2: children element matching
	actual_children := actual.ChildElements();
	// for each expected tag
	for _, match := range expected.ChildElements() {
		// find one in actual
		matched := false
		for i, ele := range actual_children {
			if compareTree(match, ele) {
				matched = true
				// remove matched
				actual_children = append(actual_children[:i], actual_children[i+1:]...)
				break;
			}
		}
		// all elements in actual data is not matched
		// or, too many elements in expected data
		if matched == false {
			return false
		}
	}
	// too many elements in actual data
	if len(actual_children) > 0 {
		return false
	}
	return true
}

// check element text content
func compareValue(expected string, actual string) bool {
	// pattern 1: ignore value  => always be true
	if ignoreExpr.MatchString(expected) {
		return true
	}
	// pattern 2: regex
	// parse node content
	group := regExpr.FindStringSubmatch(expected)
	// if it matchs the grammer like {{regex: ... }}  ==> otherwise, take it as plain text
	if len(group) > 1 {
		matcher, err := regexp.Compile(group[1])
		// can not compile regular expression --> invalid regex --> false
		if err != nil {
			return false
		}
		// use regular expression to match actual value
		return matcher.MatchString(actual)
	}
	// pattern 3: exact equal
	return expected == actual
}

// check if an element is leaf
func isLeaf(expected *Element) bool {
	// it is a leaf node if it does not have any children
	return len(expected.ChildElements()) == 0
}
```

`matchers.go`

```go
var Matchers = map[string]MatcherFunc{
 	// ... omitted
	XmlPartial:  XmlPartialMatch,
}
```

## Test (How to test it)

For `xml_partial_match.go`, more than one hundred unit test cases are added in `xml_partial_match_test.go`. Those test cases cover all input patterns for each function as possible.
In file `ft_simulation_matching_test.go`, we add test cases to make sure the matcher working properly in a simulation file.