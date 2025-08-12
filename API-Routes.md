# Media

### Objects

- **Media:**
```json 
{
  "type": "<type>",
  "title": "<title>",
  "details": "<details>",
  "poster": "<poster url (base64 mögl, aber weniger sinnvoll)>",
  "rating": "<rating>",
  "amount": "<Anzahl der verfügbaren Kopien>"
}
```

--- 

### /api/media/best-rated [GET]
- route that returns best 10 rated movies
- **return**: `[media,...]` (*media* object see media)

---


### /api/media/movies
- route that returns movies
- ?100 movies, maybe lazy loading, random order?
- **return**: `[media,...]`


---

### /api/media/series
- route that returns series
- ?100 series, maybe lazy loading, random order?
- **return**: `[media,...]`
