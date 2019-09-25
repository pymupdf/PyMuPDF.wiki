# Easiest way
First of all, use [SortedCollection](https://code.activestate.com/recipes/577197-sortedcollection/).

```python
from operator import itemgetter
from itertools import groupby

import fitz

doc = fitz.open( 'mydocument.pdf' )
pages = [ doc[ i ] for i in range( doc.pageCount ) ]

for page in pages:
  text_words = page.getTextWords()

  # The words should be ordered by y1 and x0
  sorted_words = SortedCollection( key = itemgetter( 3, 0 ) )

  for word in text_words:
    sorted_words.insert( word )

  # At this point you already have an ordered list. If you need to 
  # group the content by lines, use groupby with y1 as a key
  lines = groupby( sorted_words, key = itemgetter( 3 ) )

  # Enjoy!
```

