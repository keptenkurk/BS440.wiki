### Data format of indications 0x1b, 0x1e and 0x25
<pre><code>All multibyte values represented in unsigned int, little endian (multi byte values 
start with least significant byte).
First byte of string is byte 0.

<span style="text-decoration: underline;">0x1b:                              value                    </span> 
fixed: byte: 0                     [0x1d]
weight: byte: 1 &amp; 2                [kg*100]
timestamp: byte 5-8                Unix timestamp
person: byte 13                    [1..8]

<span style="text-decoration: underline;">0x1e:                              value                    </span>
fixed: byte 0                      [0x6f]
timestamp: byte 1-4                Unix timestamp
person: byte 5                     [1..8]
kcal: byte 6 &amp; 7                   first nibble = 0xf, [kcal]
fat: byte 8 &amp; 9                    first nibble = 0xf, [fat*10]
tbw: byte 10 &amp; 11                  first nibble = 0xf, [tbw*10] 
muscle: byte 12 &amp; 13               first nibble = 0xf, [muscle*10]
bone: byte 14 &amp; 15                 first nibble = 0xf, [bone*10]

<span style="text-decoration: underline;">0x25:                               value                   </span>
fixed: byte 0                       [0x84]
person: byte 2                      [1..8]
gender: byte 4 (1=male, 2=female)   [1|2] 
age: byte 5                         [year]
size: byte 6                        [cm]
activity: byte 8 (0=normal, 3=high) [0|3]</code></pre>