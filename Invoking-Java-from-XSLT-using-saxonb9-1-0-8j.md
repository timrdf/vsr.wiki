How to instantiate and call a Java object from within XSLT using Saxon?

(Note: [saxonb9-1-0-8j](http://sourceforge.net/projects/saxon/files/Saxon-B/9.1.0.8/saxonb9-1-0-8j.zip/download) is the last version before [Michael Kay removed Java extension support](http://old.nabble.com/Saxon-HE-9.2.0.2%3A-calling-Java-extension-function-fails-ts24853115.html).)

__Step 1:__ Add an XML namespace with the Java path to the class you want to instantiate:

```
<xsl:transform version="2.0" 
               xmlns:hash="java:java.util.HashMap"
```

__Step 2:__ Add an XSL variable, calling the Java class constructor via the XML namespace:

```
<xsl:variable name="label-cache" select="hash:new()"/>
```

__Step 3:__ Pass the Java method the Java instance before the "normal" arguments (*c.f.* `label_cache.containsKey('my_key')`):

```
<xsl:variable name="is-cached" select="hash:containsKey($label-cache,'my_key')"/>
```

__Step 4:__ Make sure Saxon actually invokes the `put` method; it's optimizer might ignore it if it would have no affect:
```
<xsl:value-of select="if(hash:put($label-cache,$labeled,$label)) then '' else hash:get($label-cache,$labeled)"/>
```

### What is next

* [[Invoking Saxon from Java]]