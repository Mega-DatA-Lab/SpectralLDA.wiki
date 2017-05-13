We use `gensim` for extracting the texts in the Wiki dump. The first time we run the following lines it goes through the entire `bz2` file and compile the dictionary, which could take hours. 

```python
import gensim.corpora.dictionary
import gensim.corpora.wikicorpus
wiki = gensim.corpora.WikiCorpus('enwiki-20170420-pages-articles.xml.bz2', processes=8, dictionary=wiki_dictionary)
wiki.dictionary.save_as_text('wiki_dictionary.txt', sort_by_word=False)
```

Once we save the dictionary, the 2nd time to construct the `WikiCorpus` object would be instantaneous. 

```python
import gensim.corpora.dictionary
import gensim.corpora.wikicorpus
wiki_dictionary = gensim.corpora.Dictionary.load_from_text('wiki_dictionary.txt')
wiki = gensim.corpora.WikiCorpus('enwiki-20170420-pages-articles.xml.bz2', processes=2, dictionary=wiki_dictionary)
```

We could use the following function to dump the Bag-of-Words of each documents in a series of `.txt.gz` files. Each line of the uncompressed text files represent one document, with only lower-case words separated by space. The punctuations are removed.

```python
import gzip

def dump_bow(corpus, partition_size=5000, limit=200):
    c = 0
    buf = ''
    for bow in corpus.get_texts():
        text = ' '.join([byte_array.decode('utf-8') for byte_array in bow])
        buf += text + '\n'
        c += 1
        if c % partition_size == 0:
            fname = 'dump-{:06d}.txt.gz'.format(c // partition_size)
            with gzip.open(fname, 'wt') as partition_file:
                partition_file.write(buf)
            buf = ''

        if limit is not None and c >= limit:
            break
```