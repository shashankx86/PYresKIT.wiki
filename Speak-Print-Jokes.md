## Jokes
Through `get_joke` function you can speak/print joke

## Print Joke

```python
import pyreskit

pyreskit.get_joke()
```
## Speak Joke

By adding `speakjok=True` it will print and speak joke
```python
import pyreskit

pyreskit.get_joke(speakjok=True)
```
> Note: Currently speak joke only support English(en) language

## Joke language 
### Language available
- English (en)
- German (de)
- Spanish (es)
- Galician (gl)
- Basque (eu)
- Italian (it)

By adding `language="<yourlangauge>"` you can change language of joke 

```python
import pyreskit

pyreskit.get_joke(language="it")
```

## Joke category
### Category available
- neutral in en, de, es, gl, eu, it
- chuck in en, it, de
- twister in de
- all in en, de, es, gl, eu, it

```python
import pyreskit

pyreskit.get_joke(language="en" ,category="chuck")
```