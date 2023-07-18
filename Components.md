### Configuration

Various configurable objects, understood by the application, such as analyzers, file formats, or hash algorithms, are collectively stored in _component collections_ and can be included or excluded from them via the `-i` and `-x` options.

When present in a collection, a component receives its _compound identifier_, formed from the name of the collection, and the base name of the component, joined using `:`. For example, components in the analyzer collection are identified using the `analyzer:` prefix, and can be collectively removed using `-x analyzer:*`.

It is possible a single component may be included in multiple collections at once, for example data hash algorithms may be used by the data analyzer for hashing arbitrary bytes, using the `data-hash:` prefix, or by the image analyzer for analyzing raw pixel data, using the `pixel-hash:` prefix. Using the proper pattern, a particular hash algorithm may be configured to be present in only one collection, both or none of them.

Some components may have configurable properties that can be browsed by running the application in the `list` mode. The identifier of a component's property is formed by joining the compound identifier of the component and the name of the property by `:`, and can be used as an option by prefixing it with `--`. For example, the estimate of the base size of a single triple in bytes in a triple store can be configured using `--analyzer:stream-factory:triple-size-estimate` as an option.

### Collections

The component collections are the primary way to group individual components in the application, serving varied purposes. 

#### `analyzer`

The analyzers are the components whose purpose is to describe individual objects they encounter using RDF. Each analyzer has a primary type of entities it supports, which also forms its name.

#### `data-format`

The data formats are components that are a part of the data analyzer, used to determine the format of arbitrary pieces of data, and parse them.

#### `xml-format`

Similar to `data-format`, but only for formats based on XML, used by the XML analyzer.

#### `container-format`

Used for formats which are determined based on a certain system of nodes, such as package formats that arise from a particular file system hierarchy.

#### `data-hash`

The hash algorithms (cryptographic and non-cryptographic) that work purely with data, as a sequence of bytes.

#### `file-hash`

The hash algorithms that also include metadata about a file when producing its hash.

#### `pixel-hash`

A mirror of `data-hash`, used by the image analyzer to hash the raw pixel data of an image.

#### `image-hash`

Used by the image analyzer, these algorithms produce hashes from bitmap graphics in a way that treats the image as a whole, such as dHash.

#### `rdf-handler`

These components are used when storing RDF data and `--ugly` and `--buffered` are both unset. In such a case, a custom handler is used for the output format (if existing). If no handler exists, `rdf-formatter` is used instead.

#### `rdf-formatter`

These components are used when RDF data is to be stored as plain triples streamed sequentially (`--buffered` is unset and either `--ugly` is specified, or no `rdf-handler` matching the output format is found).

#### `rdf-writer`

These components are used when RDF data is to be stored as a graph, saved at once (with `--buffered`).

#### `sparql-writer`

These components are used in the `search` mode, when the SPARQL Results output is to be saved.

### Individual components

The purpose of individual components as displayed by `list` is generally self-descriptive. Since the analyzers form the basis of the application, they are listed here explicitly:

<dl>
<dt><code>analyzer:object</code></dt>
<dd>This analyzer is included as a fallback if an arbitrary object is encountered. If does not do anything by default, but if `accept-everything` is enabled, it at least obtains the label of encountered entities.</dd>
<dt><code>analyzer:file-node-info</code></dt>
<dd>This is the file analyzer, accepting arbitrary files and directories. This component holds the collection of file hash algorithms, prefixed <code>file-hash:</code>.</dd>
<dt><code>analyzer:stream-factory</code></dt>
<dd>This is the data analyzer, accepting any source of data or sequence of bytes. This component holds the collection of binary formats, prefixed <code>data-format:</code>, and data hash algorithms, prefixed <code>data-hash:</code>.</dd>
<dt><code>analyzer:data-object</code></dt>
<dd>This is the data object analyzer. Excluding this component will disable describing data, but individual media objects will still be analyzed.</dd>
<dt><code>analyzer:format-object</code></dt>
<dd>This is the format object analyzer. Excluding this component will prevent any format analysis.</dd>
<dt><code>analyzer:content-type</code></dt>
<dd>This is the analyzer of individual encountered media types (MIME types). Excluding this will prevent media types from being identified in the output as URIs.</dd>
<dt><code>analyzer:path-object</code></dt>
<dd>This is the analyzer of individual paths. Excluding this will stop paths from being described.</dd>
<dt><code>analyzer:extension-object</code></dt>
<dd>This is the analyzer of individual filename extensions. Excluding this will stop extensions from being identified.</dd>
<dt><code>analyzer:xml-reader</code></dt>
<dd>The analyzer of XML documents. This component holds the collection of XML formats, prefixed <code>xml-format:</code>.</dd>
<dt><code>analyzer:x509-certificate</code></dt>
<dd>The analyzer of X.509 certificates.</dd>
<dt><code>analyzer:assembly</code></dt>
<dd>The analyzer of .NET assemblies.</dd>
<dt><code>analyzer:read-only-list.metadata-extractor.directory</code></dt>
<dd>The analyzer of metadata directories, produced by MetadataExtractor from image files.</dd>
<dt><code>analyzer:metadata-extractor.exif-directory-base</code></dt>
<dd>The analyzer of EXIF metadata in MetadataExtractor directories.</dd>
<dt><code>analyzer:metadata-extractor.xmp-directory</code></dt>
<dd>The analyzer of XMP metadata in MetadataExtractor directories.</dd>
<dt><code>analyzer:tag-lib-sharp.file</code></dt>
<dd>The analyzer of TagLibSharp files, as containers of tags.</dd>
<dt><code>analyzer:tag-lib-sharp.xmp-tag</code></dt>
<dd>The analyzer of XMP TagLibSharp tags.</dd>
<dt><code>analyzer:svg.svg-document</code></dt>
<dd>The analyzer of SVG documents from SVG.NET.</dd>
<dt><code>analyzer:swf-dot-net.io.swf</code></dt>
<dd>The analyer of Shockwave Flash animations from SwfDotNet.IO.</dd>
<dt><code>analyzer:npoi.poi-document</code></dt>
<dd>The analyzer of OLE-based documents from NPOI.</dd>
<dt><code>analyzer:npoi.ooxml.poixml-document</code></dt>
<dd>The analyzer of OOXML-based documents from NPOI.</dd>
<dt><code>analyzer:pdf-sharp-core.pdf-document</code></dt>
<dd>The analyzer of PDF documents from PdfSharpCore.</dd>
<dt><code>analyzer:html-agility-pack.html-document</code></dt>
<dd>The analyzer of HTML documents from the Html Agility Pack.</dd>
<dt><code>analyzer:archive-file</code></dt>
<dd>The analyzer of whole archives from SharpCompress.</dd>
<dt><code>analyzer:archive-reader</code></dt>
<dd>The analyzer of archives from SharpCompress, read sequentially.</dd>
<dt><code>analyzer:cabinet-archive</code></dt>
<dd>The analyzer of Cabinet archives. The analyzed archive is wrapped and handled to <code>analyzer:archive-reader</code>.</dd>
<dt><code>analyzer:disc-utils.core.file-system</code></dt>
<dd>The analyzer of file systems from DiscUtils.</dd>
<dt><code>analyzer:module</code></dt>
<dd>The analyzer of Windows executable or resource modules.</dd>
<dt><code>analyzer:win-version-info</code></dt>
<dd>The analyzer of Windows version resources, in the <code>VS_VERSIONINFO</code> format}.</dd>
<dt><code>analyzer:dos-module</code></dt>
<dd>The analyzer of DOS executables, using Aeon to execute them.</dd>
<dt><code>analyzer:delphi-object</code></dt>
<dd>The analyzer of Delphi DFM objects, stored as resources in executables.</dd>
<dt><code>analyzer:open-mcdf.compound-file</code></dt>
<dd>The analyzer of OLE compound files from OpenMcdf.</dd>
<dt><code>analyzer:package-description</code></dt>
<dd>The analyzer of packages using the <code>FILE_ID.DIZ</code> file for description.</dd>
<dt><code>analyzer:rdf-xml-analyzer.document</code></dt>
<dd>The analyzer of RDF/XML documents.</dd>
<dt><code>analyzer:async-enumerable.toimik.warc-protocol.record</code></dt>
<dd>The analyzer of WARC files from WarcProtocol.</dd>
</dl>

### Examples

<dl>
<dt><code>-x *-format:* -i *-format:html</code></dt>
<dd>Excludes all file formats from the list of components, but keeps the HTML format.</dd>
<dt><code>-x * -i analyzer:stream-factory -i analyzer:data-object</code></dt>
<dd>Only allows for the analysis of actual data, not files.</dd>
<dt><code>--analyzer:stream-factory:max-depth-for-formats ""</code></dt>
<dd>Sets this property value to null, disabling depth checks.</dd>
</dl>
