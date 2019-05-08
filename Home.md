Welcome to the lastFm wiki!

una practica de javascript amb lastFm

metodes utilitzats:

* Cerca artistes similars
* Cercar top tags
* Cercar artista per tags
* Cerca per artista
* Cerca per album
* Eliminar tags de una canço
* Afegir tags de una canço

(amb els seus respectius processar respota)

# metodes amb autenticacio

## track.addTags

Parametres

- **artist** (Required) : artista
- **track** (Required) : canço
- **tags** (Required) : etiquetes
- **api_key** (Required) 
- **api_sig** (Required) 
- **sk** (Required) : clau de sessio

Autenticacio

> Requerida

Resposta correcta

```xml
<lfm status="ok">
</lfm>
```

Errors

- 2 : Invalid service - This service does not exist
- 3 : Invalid Method - No method with that name in this package
- 4 : Authentication Failed - You do not have permissions to access the service
- 5 : Invalid format - This service doesn't exist in that format
- 6 : Invalid parameters - Your request is missing a required parameter
- 7 : Invalid resource specified
- 8 : Operation failed - Something else went wrong
- 9 : Invalid session key - Please re-authenticate
- 10 : Invalid API key - You must be granted a valid key by last.fm
- 11 : Service Offline - This service is temporarily offline. Try again later.
- 13 : Invalid method signature supplied
- 16 : There was a temporary error processing your request. Please try again
- 26 : Suspended API key - Access for your account has been suspended, please contact Last.fm
- 29 : Rate limit exceeded - Your IP has made too many requests in a short period



## track.removeTag

Parametres

- **artist** (Required) : artista
- **track** (Required) : canço
- **tags** (Required) : etiquetes
- **api_key** (Required) 
- **api_sig** (Required) 
- **sk** (Required) : clau de sessio

Autenticacio

> Requerida

Resposta correcta

```xml
<lfm status="ok">
</lfm>
```

Errors

- 2 : Invalid service - This service does not exist
- 3 : Invalid Method - No method with that name in this package
- 4 : Authentication Failed - You do not have permissions to access the service
- 5 : Invalid format - This service doesn't exist in that format
- 6 : Invalid parameters - Your request is missing a required parameter
- 7 : Invalid resource specified
- 8 : Operation failed - Something else went wrong
- 9 : Invalid session key - Please re-authenticate
- 10 : Invalid API key - You must be granted a valid key by last.fm
- 11 : Service Offline - This service is temporarily offline. Try again later.
- 13 : Invalid method signature supplied
- 16 : There was a temporary error processing your request. Please try again
- 26 : Suspended API key - Access for your account has been suspended, please contact Last.fm
- 29 : Rate limit exceeded - Your IP has made too many requests in a short period


# Metodes sense autenticacio

## artist.getSimilar

Parametres

- **limit** (Opcional) : numero maxim d'artistes similars que es volen treure
- **artist** (Required) : artista
- **autocorrect[0|1]** (Opcional) : transforme el nom de l'artista que pot no existir a un que hi es
- **mbid** (Opcional) : el id que te a musicbrainz(una app d'escriptori i pagina web) 
- **api_key** (Required) 

Autenticacio

> No requerida

Resposta correcta

```xml
<similarartists artist="Cher">
  <artist>
    <name>Sonny & Cher</name>
    <mbid>3d6e4b6d-2700-458c-9722-9021965a8164</mbid>
    <match>1</match>
    <url>www.last.fm/music/Sonny%2B%2526%2BCher</url>
    <image size="small">http://userserve-ak.last.fm/serve/34/71168880.png</image>
    <image size="medium">http://userserve-ak.last.fm/serve/64/71168880.png</image>
    <image size="large">http://userserve-ak.last.fm/serve/126/71168880.png</image>
    <image size="extralarge">http://userserve-ak.last.fm/serve/252/71168880.png</image>
    <image size="mega">http://userserve-ak.last.fm/serve/500/71168880/Sonny++Cher.png</image>
    <streamable>1</streamable>
  </artist>
  ...
</similarartists>
```

Errors

- 2 : Invalid service - This service does not exist
- 3 : Invalid Method - No method with that name in this package
- 4 : Authentication Failed - You do not have permissions to access the service
- 5 : Invalid format - This service doesn't exist in that format
- 6 : Invalid parameters - Your request is missing a required parameter
- 7 : Invalid resource specified
- 8 : Operation failed - Something else went wrong
- 9 : Invalid session key - Please re-authenticate
- 10 : Invalid API key - You must be granted a valid key by last.fm
- 11 : Service Offline - This service is temporarily offline. Try again later.
- 13 : Invalid method signature supplied
- 16 : There was a temporary error processing your request. Please try again
- 26 : Suspended API key - Access for your account has been suspended, please contact Last.fm
- 29 : Rate limit exceeded - Your IP has made too many requests in a short period



## artist.getTopTags

Parametres

- **artist** (Required) : artista
- **autocorrect[0|1]** (Opcional) : transforme el nom de l'artista que pot no existir a un que hi es
- **mbid** (Opcional) : el id que te a musicbrainz(una app d'escriptori i pagina web) 
- **api_key** (Required) 

Autenticacio

> No requerida

Resposta correcta

```xml
<toptags artist="Cher">
  <tag>
    <name>pop</name>
    <url>http://www.last.fm/tag/pop</url>
  </tag>
  ...
</toptags>
```

Errors

- 2 : Invalid service - This service does not exist
- 3 : Invalid Method - No method with that name in this package
- 4 : Authentication Failed - You do not have permissions to access the service
- 5 : Invalid format - This service doesn't exist in that format
- 6 : Invalid parameters - Your request is missing a required parameter
- 7 : Invalid resource specified
- 8 : Operation failed - Something else went wrong
- 9 : Invalid session key - Please re-authenticate
- 10 : Invalid API key - You must be granted a valid key by last.fm
- 11 : Service Offline - This service is temporarily offline. Try again later.
- 13 : Invalid method signature supplied
- 16 : There was a temporary error processing your request. Please try again
- 26 : Suspended API key - Access for your account has been suspended, please contact Last.fm
- 29 : Rate limit exceeded - Your IP has made too many requests in a short period



## tag.getTopTags

Parametres

- **api_key** (Required) 

Autenticacio

> No requerida

Resposta correcta

```xml
<toptags>
  <tag>
    <name>rock</name>
    <count>1994155</count>
    <url>www.last.fm/tag/rock</url>
  </tag>
  ...
</toptags>
```

Errors

- 2 : Invalid service - This service does not exist
- 3 : Invalid Method - No method with that name in this package
- 4 : Authentication Failed - You do not have permissions to access the service
- 5 : Invalid format - This service doesn't exist in that format
- 6 : Invalid parameters - Your request is missing a required parameter
- 7 : Invalid resource specified
- 8 : Operation failed - Something else went wrong
- 9 : Invalid session key - Please re-authenticate
- 10 : Invalid API key - You must be granted a valid key by last.fm
- 11 : Service Offline - This service is temporarily offline. Try again later.
- 13 : Invalid method signature supplied
- 16 : There was a temporary error processing your request. Please try again
- 26 : Suspended API key - Access for your account has been suspended, please contact Last.fm
- 29 : Rate limit exceeded - Your IP has made too many requests in a short period



## tag.getTopArtists

Parametres

- ## **tag** (Required): etiqueta

- **limit** (Opcional) : numero maxim d'artistes similars que es volen treure

- **page** (Opcional) : numero de pagina

- **api_key** (Required) 

Autenticacio

> No requerida

Resposta correcta

```xml
<topartists tag="Disco">
  <artist rank="">
    <name>ABBA</name>
    <mbid>d87e52c5-bb8d-4da8-b941-9f4928627dc8</mbid>
    <url>http://www.last.fm/music/ABBA</url>
    <streamable>1</streamable>
    <image size="small">...</image>
    <image size="medium">...</image>
    <image size="large">...</image>
  </artist>
  ...
</topartists>
```

Errors

- 2 : Invalid service - This service does not exist
- 3 : Invalid Method - No method with that name in this package
- 4 : Authentication Failed - You do not have permissions to access the service
- 5 : Invalid format - This service doesn't exist in that format
- 6 : Invalid parameters - Your request is missing a required parameter
- 7 : Invalid resource specified
- 8 : Operation failed - Something else went wrong
- 9 : Invalid session key - Please re-authenticate
- 10 : Invalid API key - You must be granted a valid key by last.fm
- 11 : Service Offline - This service is temporarily offline. Try again later.
- 13 : Invalid method signature supplied
- 16 : There was a temporary error processing your request. Please try again
- 26 : Suspended API key - Access for your account has been suspended, please contact Last.fm
- 29 : Rate limit exceeded - Your IP has made too many requests in a short period

## artist.search

## album.search

## user.getinfo

## auth.getsession



