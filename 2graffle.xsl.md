This page provides an overview of the structure of an OmniGraffle file that [2graffle.xsl](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl) generates when it is chosen as part of the [[2grph.xsl]] pattern. See also [2grph.xsl#2graffle](https://github.com/timrdf/vsr/wiki/2grph.xsl#2graffle).

See [[Provenance Capture in vsr2.xsl]] for a description of an output parallel to that described below.

[CreationDate](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L94):
```
      <key>CreationDate</key>
      <string>2015-05-10 19:15:15 Z</string>
```

A [hidden, locked graphic at 0,0,10,10](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L108) with a [[GRDDL]] link:

```
<dict>
 <key>http://www.w3.org/2003/g/data-view#transformation</key>
 <string>https://raw.github.com/timrdf/vsr/master/src/xsl/grddl/graffle.xsl</string>
</dict>
```

[UserInfo](https://github.com/timrdf/vsr/blob/master/src/xsl/to/graffle.xsl#L407):
```
<key>Link</key>
<dict>
   <key>url</key>
   <string>http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc1/version/2014-Feb-21/commit/16</string>
</dict>
<key>UserInfo</key>
<dict>
   <key>http://open.vocab.org/terms/originatingVisualArtifact</key>
   <string>http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc1-reverts/version/2015-Apr-22/visualization/2015/05/10/T/19/15/11</string>
   <key>http://open.vocab.org/terms/visualContext</key>
   <string>http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc1-reverts/version/2015-Apr-22/visualization/2015/05/10/T/19/15/11</string>
   <key>http://open.vocab.org/terms/vid_local_name</key>
   <string>/graphic/1004</string>
   <key>http://open.vocab.org/terms/originatingVisualForm</key>
   <string>http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc1-reverts/version/2015-Apr-22/visualization/2015/05/10/T/19/15/11/graphic/1004</string>
   <key>http://purl.org/twc/vocab/vsr#depicts</key>
   <string>http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc1/version/2014-Feb-21/commit/16</string>
   <key>http://open.vocab.org/terms/curieTypeList</key>
   <string>http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc1/vocab/Minor, http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc1/vocab/Commit</string>
   <key>http://open.vocab.org/terms/vid_given</key>
   <string>http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc1/version/2014-Feb-21/commit/16</string>
   <key>http://open.vocab.org/terms/vid</key>
   <string>1004</string>
</dict>
```
[ModificationDate](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L206):
```
      <key>ModificationDate</key>
      <string>2015-05-10 19:15:15 Z</string>
```