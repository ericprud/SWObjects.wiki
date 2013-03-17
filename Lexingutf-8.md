Lexing UTF-8

[[http://www.w3.org/TR/turtle/#grammar-production-PN_CHARS_BASE]] is defined in terms of unicode characters. This is trivially converted to a UTF-8 parser by e.g. [[http://www.w3.org/2005/03/23-lex-U]]:

<table>
<tr><td>AZ</td><td>[A-Z]          </td><td>A-Z          </td><td> [A-Z]<td></tr>
<tr><td>az</td><td>[a-z]          </td><td>a-z          </td><td>|[a-z]<td></tr>
<tr><td>ÀÖ</td><td>[#x00C0-#x00D6]</td><td>c380-c396    </td><td>|\xC3[\x80-\x96]<td></tr>
<tr><td>Øö</td><td>[#x00D8-#x00F6]</td><td>c398-c3b6    </td><td>|\xC3[\x98-\xB6]<td></tr>
<tr><td>ø˿</td><td>[#x00F8-#x02FF]</td><td>c3b8-cbbf    </td><td>|\xC3[\xB8-\xBF]|[\xC4-\xCB][\x80-\xBF]<td></tr>
<tr><td>Ͱͽ</td><td>[#x0370-#x037D]</td><td>cdb0-cdbd    </td><td>|\xCD[\xB0-\xBD]<td></tr>
<tr><td>Ϳ῿</td><td>[#x037F-#x1FFF]</td><td>cdbf-e1bfbf  </td><td>|\xCD\xBF|[\xCE-\xDF][\x80-\xBF]|\xE0[\xA0-\xBF][\x80-\xBF]|\xE1[\x80-\xBF][\x80-\xBF]<td></tr>
<tr><td>‌‍</td><td>[#x200C-#x200D]</td><td>e2808c-e2808d</td><td>|\xE2\x80[\x8C-\x8D]<td></tr>
<tr><td>⁰↏</td><td>[#x2070-#x218F]</td><td>e281b0-e2868f</td><td>|\xE2(\x81[\xB0-\xBF]|[\x82-\x85][\x80-\xBF]|\x86[\x80-\x8F])<td></tr>
<tr><td>Ⰰ⿯</td><td>[#x2C00-#x2FEF</td><td> e2b080-e2bfaf</td><td>|\xE2([\xB0-\xBE][\x80-\xBF]|\xBF[\x80-\xAF])<td></tr>
<tr><td>、퟿</td><td>[#x3001-#xD7FF]</td><td>e38081-ed9fbf</td><td>|\xE3(\x80[\x81-\xBF]|[\x81-\xBF][\x80-\xBF])|[\xE4-\xEC][\x80-\xBF][\x80-\xBF]|[\xE1-\xEC][\x80-\xBF][\x80-\xBF]|\xED[\x80-\x9F][\x80-\xBF]<td></tr>
<tr><td>豈﷏</td><td>[#xF900-#xFDCF]</td><td>efa480-efb78f</td><td>|\xEF([\xA4-\xB6][\x80-\xBF]|\xB7[\x80-\x8F])<td></tr>
<tr><td>ﷰ�</td><td>[#xFDF0-#xFFFD]</td><td>efb7b0-efbfbd</td><td>|\xEF(\xB7[\xB0-\xBF]|[\xB8-\xBE][\x80-\xBF]|\xBF[\x80-\xBD])<td></tr>
<tr><td>𐀀󯿿</td><td>[#x10000-#xEFFFF]</td><td>f0908080-f3afbfbf</td><td>|\xF0[\x90-\xBF][\x80-\xBF][\x80-\xBF]<br/>
|[\xF1-\xF2][\x80-\xBF][\x80-\xBF][\x80-\xBF]<br/>
|\xF3[\x80-\xAF][\x80-\xBF][\x80-\xBF]<td></tr>
</table>

<table>
<tr><td> [\x00-\x09\x0B-\x0C\x0E-\x26\x28-\x5B\x5D-\x7F]</td></tr>
<tr><td>|[\xC2-\xDF][\x80-\xBF]</td></tr>
<tr><td>|\xE0[\xA0-\xBF][\x80-\xBF]</td></tr>
<tr><td>|[\xE1-\xEC][\x80-\xBF][\x80-\xBF]</td></tr>
<tr><td>|[\xE1-\xEC][\x80-\xBF][\x80-\xBF]</td></tr>
<tr><td>|\xED[\x80-\x9F][\x80-\xBF]</td></tr>
<tr><td>|[\xEE-\xEF][\x80-\xBF][\x80-\xBF]</td></tr>
<tr><td>|\xF0[\x90-\xBF][\x80-\xBF][\x80-\xBF]</td></tr>
<tr><td>|[\xF1-\xF3][\x80-\xBF][\x80-\xBF][\x80-\xBF]</td></tr>
<tr><td>|\xF4([\x80-\x8E][\x80-\xBF][\x80-\xBF]|\x8F([\x80-\xBE][\x80-\xBF]|\xBF[\x80-\xBF]))</td></tr>
<tr><td>|{ECHAR}|{UCHAR}</td></tr>
</table>


ascii boundaries "\x00\x09!#[]" correspond to "\u0000\u0009\u000b\u000c\u000e\u0021\u0023\u005b\u005d\u007f".

utf-8 boundaries "\u07ff\u0800\u0fff\u1000\ucfff\ud000\ud7ff\ue000\uffff\U00010000\U0003ffff\U00040000\U000fffff\U00100000\U0010ffff" correspond to "\u0080\u07ff\u0800\u0fff\u1000\ucfff\ud000\ud7ff\ue000\uffff\U00010000\U0003ffff\U00040000\U000fffff\U00100000\U0010ffff"