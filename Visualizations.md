`RE`s and `Parser`s can be visualized using `Regex.Internal.Debug`. Here are some examples.

### URI

```hs
>>> :set -XOverloadedStrings
>>> import Control.Applicative
>>> import qualified Regex.List as R
>>> import qualified Data.CharSet as CS
>>> :{
data URI = URI
  { scheme    :: Maybe String
  , authority :: Maybe String
  , path      :: String
  , query     :: Maybe String
  , fragment  :: Maybe String
  } deriving Show
:}
>>> :{
uriRE :: R.RE Char URI
uriRE = URI
  <$> optional (R.someStringOf (CS.not ":/?#") <* R.single ':')
  <*> optional (R.list "//" *> R.manyStringOf (CS.not "/?#"))
  <*> R.manyStringOf (CS.not "?#")
  <*> optional (R.single '?' *> R.manyStringOf (CS.not "#"))
  <*> optional (R.single '#' *> R.manyList)
:}
>>>
>>> import Regex.Internal.Debug
>>> writeFile "uri.dot" $ reToDot (Just (CS.elems CS.ascii, dispCharRanges)) uriRE
>>> writeFile "uri_p.dot" $ parserToDot (Just (CS.elems CS.ascii, dispCharRanges)) (R.compile uriRE)
>>> writeFile "uri_p_ignore.dot" $ parserToDot (Just (CS.elems CS.ascii, dispCharRanges)) (R.compile (() <$ uriRE))
>>> :! dot -Tpng -o uri.png uri.dot
>>> :! dot -Tpng -o uri_p.png uri_p.dot
>>> :! dot -Tpng -o uri_p_ignore.png uri_p_ignore.dot
```


<p align="center">
<img src="https://github.com/meooow25/parser-regex/assets/13716304/28d3753e-5a0e-4d07-a33b-f8c3c7fb563c" width="900">
<br/>
uri.png
</p>

<p align="center">
<img src="https://github.com/meooow25/parser-regex/assets/13716304/ae247229-3e6d-4575-8095-ddd1e977493d" width="900">
<br/>
uri_p.png
</p>

<p align="center">
<img src="https://github.com/meooow25/parser-regex/assets/13716304/30aaebff-c550-43bb-9a6e-6681fbbc2a1c" width="300">
<br/>
uri_p_ignore.png
</p>
