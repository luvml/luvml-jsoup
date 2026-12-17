# luvml-jsoup

**Parse any HTML with [jsoup](https://jsoup.org/), then work with it as [luvml](https://github.com/luvml/luvml)'s typed tree — with your own elements as Java classes.**

A small bridge, three classes: jsoup reads HTML from the wild, the bridge turns it into luvml elements, and the tags you registered come out as your own types.

```java
package app;

import luvml.element.*;
import luvml.element.SemanticElementTagNameClassNameMapping.*;

public class ProductCard_E extends SemanticBlockContainerElement<ProductCard_E>
        implements LowerKebabFromCamelCase_E {              // ProductCard_E is <product-card>

    public ProductCard_E() { super(ProductCard_E.class); }

    public String sku() { return attr("sku"); }
}
```

```java
import static luvml.jsoup2luvml.SemanticElementConverter.*;
import org.jsoup.Jsoup;

var html = "<main><product-card sku='ABC-123'><h3>Wireless Headphones</h3></product-card><p>Free shipping</p></main>";

var converter = semanticElementConverter(
    def(ProductCard_E.class, ProductCard_E::new));          // one line per element

for (var card : converter.filter(Jsoup.parse(html), ProductCard_E.class))
    System.out.println(card.sku() + ": " + card.textContent());      // ABC-123: Wireless Headphones
```

```xml
<dependency>
    <groupId>io.github.luvml</groupId>
    <artifactId>luvml-jsoup</artifactId>
    <version>2.0</version>
</dependency>
<dependency>
    <groupId>io.github.luvml</groupId>
    <artifactId>luvml</artifactId>
    <version>2.7</version>
</dependency>
```

**Requires:** JDK 21+. It brings jsoup 1.17.2. Declare luvml yourself, as above: luvml-jsoup 2.0 was built with luvml 2.0 and would otherwise bring that one; it runs unchanged on luvml 2.7, for which this page is written.

## Reading a tree

`filter(document, type)` finds every element of one type, however deep. To walk a whole page, convert its body and switch over the nodes. Your own types need no cast:

```java
print(converter.createSemanticElement(Jsoup.parse(html).body()));

static void print(Frag_I<?> node) {
    switch (node) {
        case ProductCard_E card -> System.out.println("card " + card.sku());
        case ContainerElement_I<?> other -> {
            System.out.println("<" + other.tagName() + ">");
            for (var child : other.childNodes()) print(child);
        }
        case Text_I<?> text -> System.out.println(text.text());
        default -> {}
    }
}
```

Standard HTML elements come out as luvml's own element classes, told apart by `tagName()`. The switch needs its `default`, because anyone may add an element type. For a switch that the compiler checks for completeness, go by the kind of node instead (`node.fragType()`), as in [luvml's internals](https://github.com/luvml/luvml/blob/main/luvml_internals.md).

What every element offers, yours included:

- `attr("sku")` is the text of an attribute or null; `attribute("sku").optString()`, `.optBoolean()` and the like give an `Optional`.
- `textContent()` is all the text inside, as in a browser.
- `children()`, `childNodes()`, and on a container of yours `findChild(Type.class)` and `findChildren(Type.class)` for the direct children of one type.

## Writing the same elements

The class works in both directions. A one-line factory method makes it part of the DSL:

```java
import static luvml.E.*;
import static luvml.A.*;
import luvml.o.HtmlRenderer;

static ProductCard_E productCard(Frag_I<?>... content) {
    return new ProductCard_E().____(content);
}

var card = productCard(attr("sku", "XYZ-789"), class_("featured"),
    h3("Bluetooth Speaker"),
    p("In stock"));

HtmlRenderer.asString(card);
// <product-card sku="XYZ-789" class="featured"><h3>Bluetooth Speaker</h3><p>In stock</p></product-card>
```

## Tag names

The class name becomes the tag name, without the `_E`, by the interface you choose:

- `LowerKebabFromCamelCase_E`: `ProductCard_E` is `<product-card>`, the form of web components. Use this one for HTML.
- `LowerCase_E`: `ProductCard_E` is `<productcard>`.
- `XmlNamespaceColonAtUnderscores_E`: `Blog_Post_E` is `<blog:post>`.
- `CamelCase_E`: `ProductCard_E` is `<productCard>`, and `PreserveCase_E` keeps `<ProductCard>`. **For XML only:** jsoup's HTML parser writes every tag and attribute name in lower case, so these never match in parsed HTML. Read such documents with jsoup's XML parser:

```java
var doc = Jsoup.parse("<catalogItem maxPrice='9'/>", "", Parser.xmlParser());
var item = converter.createSemanticElement(doc.child(0));
```

## Standard HTML only

Without elements of your own there is nothing to register:

```java
var body = new StandardHtmlConverter().convertDocument(Jsoup.parse(html));    // the <body>, as a luvml element
var one = StandardHtmlConverter.convertElement(jsoupElement);                 // a single element
```

## Good to know

- Attribute names are lower case after HTML parsing too: name them `data-max-price` or `maxprice`, not `maxPrice`.
- `converter.convertMixedFragment(html)` converts a piece of HTML into a `luvml.Frags` group of its elements. Text that stands beside them at the top level is left out; convert the `body()` as above when you need it.
- The content of `<style>` and `<script>` is kept as a CDATA node and rendered as one, which a browser does not accept in HTML. Leave these two out of a page that you parse and render again.
- Elements are found by tag name in a map and made by the constructor you gave; there is no reflection.

## Related Projects

- **[luvml](https://github.com/luvml/luvml)** — the typed HTML DSL and tree this converts into
- **[luvx-base](https://github.com/luvml/luvx-base)** — the fragment types (`Frag_I`, `Element_I`, `Text_I`) used above

## License

Apache License 2.0 — see [LICENSE](LICENSE).
