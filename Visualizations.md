`RE`s and `Parser`s can be visualized using `Regex.Internal.Debug`. Here are some examples.

### URI

```hs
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

### Int range

```hs
>>> import qualified Regex.List as R
>>> import qualified Data.CharSet as CS
>>> re = R.intRangeDec (pure ()) (123,4567)
>>> writeFile "num.dot" $ reToDot (Just (CS.elems CS.ascii, dispCharRanges)) re
>>> writeFile "num_p.dot" $ parserToDot (Just (CS.elems CS.ascii, dispCharRanges)) (R.compile re)
>>> writeFile "num_p_ignore.dot" $ parserToDot (Just (CS.elems CS.ascii, dispCharRanges)) (R.compile (() <$ re))
>>> :! dot -Tpng -o num.png num.dot
>>> :! dot -Tpng -o num_p.png num_p.dot
>>> :! dot -Tpng -o num_p_ignore.png num_p_ignore.dot
```

<p align="center">
<img src="https://github.com/meooow25/parser-regex/assets/13716304/955e9a78-d80a-4f69-bb42-3444869f03fd" width="900">
<br/>
num.png
</p>

<p align="center">
<img src="https://github.com/meooow25/parser-regex/assets/13716304/95d0a5ce-b4d7-4f9c-a15b-978624fb13d3" width="900">
<br/>
num_p.png
</p>

<p align="center">
<img src="https://github.com/meooow25/parser-regex/assets/13716304/3be8827a-a70d-42a0-a631-70c10bb96ddd" width="500">
<br/>
num_p_ignore.png
</p>