# Compression Libraries

Squash binds a lot of libraries, but not all of them.  This is an attempt to put together a list of implementations which are not included in Squash, and point out any hurdles there may be in getting them included.

Note that, in addition to this list, there as a [plugin-request](https://github.com/quixdb/squash/labels/plugin-request) label in the issue tracker.

This list is very incomplete.  Other lists:

* [CompFuzz](https://github.com/nemequ/compfuzz/wiki/Results)
* [Large Text Compression Benchmark](http://www.mattmahoney.net/dc/text.html)
* [lzbench](https://github.com/inikep/lzbench)

<table>
  <thead>
    <tr>
      <th>Implementation</th>
      <th>Issue</th>
      <th>License</th>
      <th>Compatibility</th>
      <th>Complications</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href=""></a></td>
      <td><a href=""></a></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><a href="https://developer.apple.com/library/prerelease/ios/documentation/Performance/Reference/Compression/index.html">Apple API</a></td>
      <td><a href="https://github.com/quixdb/squash/issues/146">146</a></td>
      <td>Proprietary</td>
      <td>lz4, zlib</td>
      <td>Apple (OS X and iOS) only, too new for Travis</td>
    </tr>
    <tr>
      <td><a href="http://balz.sourceforge.net/">BALZ</a></td>
      <td><a href="https://github.com/quixdb/squash/issues/20">20</a></td>
      <td>Public Domain</td>
      <td></td>
      <td>Not designed as a library, requires work much like CRUSH did</td>
    </tr>
    <tr>
      <td><a href="http://encode.ru/threads/1909-Tree-alpha-v0-1-download">GLZA</a></td>
      <td></td>
      <td>Apache 2.0</td>
      <td></td>
      <td>No real API</td>
    </tr>
    <tr>
      <td><a href="https://github.com/ebiggers/libdeflate">libdeflate</a></td>
      <td><a href="https://github.com/quixdb/squash/issues/171">171</a></td>
      <td>Public Domain</td>
      <td>zlib</td>
      <td></td>
    </tr>
    <tr>
      <td><a href="http://freearc.org/Research.aspx">FreeArc</a></td>
      <td><a href="https://github.com/quixdb/squash/issues/18">18</a></td>
      <td>GPLv2</td>
      <td></td>
      <td>Insane API</td>
    </tr>
    <tr>
      <td><a href="https://software.intel.com/en-us/articles/igzip-a-high-performance-deflate-compressor-with-optimizations-for-genomic-data">igzip</a></td>
      <td><a href="https://github.com/quixdb/squash/issues/100">100</a></td>
      <td></td>
      <td>zlib</td>
      <td>Unidirectional, options are compile-time only</td>
    </tr>
    <tr>
      <td><a href="https://software.intel.com/en-us/node/503340">IPP</a></td>
      <td></td>
      <td>Proprietary</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><a href="https://github.com/inikep/lz5">LZ5</a></td>
      <td></td>
      <td>BSD</td>
      <td></td>
      <td>Should be trivial, just copy the LZ4 plugin and make some minor changes</td>
    </tr>
    <tr>
      <td><a href="https://github.com/anthrotype/lzcomp/tree/master/mtx">lzcomp</a></td>
      <td></td>
      <td>MTX</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><a href="http://www.matcode.com/lzmat.htm">LZMAT</a></td>
      <td></td>
      <td>GPL</td>
      <td></td>
      <td>Writes outside provided buffers, author unresponsive to bug reports</td>
    </tr>
    <tr>
      <td><a href="http://www.oberhumer.com/products/lzo-professional/">LZO Professional</a></td>
      <td></td>
      <td>Proprietary</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><a href="https://sites.google.com/site/powturbo/">LzTurbo</a></td>
      <td></td>
      <td>Proprietary</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><a href="https://github.com/mathieuchartier/mcm">MCM</a></td>
      <td><a href="https://github.com/quixdb/squash/issues/27">27</a></td>
      <td>GPLv2</td>
      <td></td>
      <td>API needs work</td>
    </tr>
    <tr>
      <td><a href="https://github.com/richgel999/miniz">miniz</a></td>
      <td></td>
      <td>Public Domain</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><a href="http://1wt.eu/projects/libslz/">SLZ</a></td>
      <td><a href="https://github.com/quixdb/squash/issues/172">172</a></td>
      <td>X11</td>
      <td>zlib</td>
      <td>Compression-only</td>
    </tr>
    <tr>
      <td><a href="http://www.radgametools.com/oodle.htm">Oodle</a></td>
      <td></td>
      <td>Proprietary</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><a href="https://github.com/google/zopfli">Zopfli</a></td>
      <td><a href="https://github.com/quixdb/squash/issues/3">3</a></td>
      <td>Apache 2.0</td>
      <td>zlib</td>
      <td>Compression-only</td>
    </tr>
    <tr>
      <td><a href="http://wimlib.net/">wimlib</a></td>
      <td></td>
      <td>GPLv2</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><a href="http://msdn.microsoft.com/en-us/library/windows/hardware/ff552127%28v=vs.85%29.aspx">Windows API</a></td>
      <td><a href="https://github.com/quixdb/squash/issues/54">54</a></td>
      <td>Proprietary</td>
      <td></td>
      <td>Windows-only</td>
    </tr>
  </tbody>
</table>