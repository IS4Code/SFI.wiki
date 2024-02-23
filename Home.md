## Usage

The usage of the application and the supported options can be displayed by passing `-?` as the command-line option.

`Usage: (describe|search|list|about|options) [options] input... output`

### Modes

The application operates in five modes: `describe`, `search`, `list`, `about`, and `options`:

#### `describe`

This is the primary usage mode of the application. In this mode, it loads a collection of input files and describes them using RDF, saving the output in a desired RDF serialization format to the last file specified.

#### `search`

In this mode, the application requires a list of SPARQL queries (passed via `-s`) in addition to the input files and evaluates them on the RDF descriptions, saving the output in a desired SPARQL results serialization format to the last file specified.

#### `list`

In this mode, it only displays a list of supported [components](Components) and their properties, which can be used to configure them further. The input or output files are not used.

#### `about`

In this mode, the names of components (such as `analyzer:object`) or collections (such as `analyzer`) are expected, showing information about them, such as their type, properties, descriptions thereof, or in which assembly they are defined.

#### `options`

In this mode, the application generates an XML document from the supplied options, storing it in the output file.

### Input and output

Input files support wildcard characters like `?` and `*` to select multiple files at once. Additionally, several special paths with custom handling are supported:

#### `-`, `/dev/fd/0`, or `/dev/stdin` (only for the console application)

When used as the input, uses the standard input stream to provide the data, in case you want to enter it directly or pipe from another process.

#### `-`, `/dev/fd/1`, or `/dev/stdout` (only for the console application)

When used as the output, writes it to the standard output stream, appearing directly in the console or piped to another process.

#### `/dev/fd/2` or `/dev/stderr`

When used as the output, uses the standard error stream. May be useful if you want to see the RDF data but use the standard output for file extraction.

#### `/dev/null` (or `NUL` on Windows, case-insensitive)

When used as the output, any produced data is simply discarded (useful if you only want to see the log or perform extraction).

#### `/dev/clipboard`

Attempts to load the data from the clipboard or store it there, if used as the output. Does not work in the portable distribution and may not be usable in some browsers.

#### `/dev/picker`

Only available on the Windows distributions. When this path is encountered, a file dialog is opened to choose the file to load or save into.

#### `/dev/folderpicker`

Only available on the Windows distributions. When this path is encountered, a folder dialog is opened to choose the folder to load as the input.

### Options

Additional arguments given to the application must be passed as options before the input files, beginning with `-` for the short form or `--` for the long form. The options may also be provided equivalently through a [configuration XML file](Configuration-XML).

<table>
<tr>
<th>Short form</th>
<th>Long form</th>
<th>Argument</th>
<th>Description</th>
</tr>
<tr>
<th><code>q</code></th>
<th><code>quiet</code></th>
<td></td>
<td>No logging messages, normally sent to the standard error, are produced.</td>
</tr>
<tr>
<th><code>i</code></th>
<th><code>include</code></th>
<td>pattern</td>
<td>From the previously excluded components, includes those matching the pattern.</td>
</tr>
<tr>
<th><code>e</code></th>
<th><code>exclude</code></th>
<td>pattern</td>
<td>From the previously included components, excludes those matching the pattern.</td>
</tr>
<tr>
<th><code>f</code></th>
<th><code>format</code></th>
<td>extension or MIME type</td>
<td>Sets the RDF serialization format of the output (ttl, jsonld, rdf etc.) in case of <code>describe</code>, or the SPARQL results format in case of <code>search</code>. Also deduced from the output file extension.</td>
</tr>
<tr>
<th><code>h</code></th>
<th><code>hash</code></th>
<td>pattern</td>
<td>Set the primary data hash algorithm. The algorithm is also included as a component. Only a sufficiently collision-resistant hash algorithm should be used.</td>
</tr>
<tr>
<th><code>c</code></th>
<th><code>compress</code></th>
<td></td>
<td>Enables gzip compression for the output.</td>
</tr>
<tr>
<th><code>m</code></th>
<th><code>metadata</code></th>
<td></td>
<td>Adds annotation metadata to the output.</td>
</tr>
<tr>
<th><code>d</code></th>
<th><code>data-only</code></th>
<td></td>
<td>Only treats the input files as plain data, without file information.</td>
</tr>
<tr>
<th><code>u</code></th>
<th><code>ugly</code></th>
<td></td>
<td>Use compact, non-pretty mode of RDF output writing.</td>
</tr>
<tr>
<th><code>o</code></th>
<th><code>only-once</code></th>
<td></td>
<td>Do not process the same entity again if encountered multiple times.</td>
</tr>
<tr>
<th><code>b</code></th>
<th><code>buffered</code></th>
<td>one of <code>none</code> (<code>0</code>), <code>temporary</code> (<code>1</code>), or <i>(default if unspecified)</i> <code>full</code> (<code>2</code>)</td>
<td>Sets the level of graph buffering of data. With <code>full</code>, all triples are buffered in a single graph before written out. With <code>temporary</code> (default), triples are temporarily buffered in an intermediate graph.</td>
</tr>
<tr>
<th><code>r</code></th>
<th><code>root</code></th>
<td>URI</td>
<td>Sets the URI prefix that is used for unique entities which do not have a stable identifier. Without this option, only blank nodes are used. A prefix like <code>urn:uuid:</code> or a Skolem IRI prefix, under <code>/.well-known/genid/</code>, is recommended.</td>
</tr>
<tr>
<th><code>s</code></th>
<th><code>sparql-query</code></th>
<td>file</td>
<td>The given file is executed as a <a href="SPARQL">SPARQL</a> query, in case of <code>describe</code> for selecting files, or in case of <code>search</code> to query for information from the description.</td>
</tr>
<tr>
<th><code>p</code></th>
<th><code>plugin</code></th>
<td>id</td>
<td>Loads a <a href="Plugins">plugin</a> with a particular identifier.</td>
</tr>
<tr>
<th><code>C</code></th>
<th><code>config</code></th>
<td>file</td>
<td>Load additional <a href="Configuration-XML">configuration</a> from a file.</td>
</tr>
</table>

### Examples

<dl>
<dt><code>describe dir/* out.ttl</code></dt>
<dd>Describes all files in <code>dir</code> using the default components, and saves the RDF output to <code>out.ttl</code>.</dd>
<dt><code>describe -d -h sha1 dir out.ttl</code></dt>
<dd>The same as above, but only loads the files in the directory as data (<code>-d</code>), without storing their names or other metadata. In addition to that, the SHA-1 hash algorithm is used to produce <code>ni:</code> URIs for content.</dd>
<dt><code>describe -f rdf dir -</code></dt>
<dd>As above, but writes the RDF description as RDF/XML to the standard output.</dd>
<dt><code>describe -b -f jsonld dir -</code></dt>
<dd>Writes the RDF description in JSON-LD instead. This requires buffering the output (<code>-b</code>).</dd>
<dt><code>describe -r urn:uuid: dir -</code></dt>
<dd>Does not use blank nodes to identify entities, instead using URIs starting with <code>urn:uuid:</code>.</dd>
<dt><code>describe -x *-hash:* -i data-hash:sha1 dir -</code></dt>
<dd>Does not use any of the supported hash algorithms, with the exception of SHA-1, to describe data.</dd>
</dl>
