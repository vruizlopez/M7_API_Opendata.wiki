¡Bienvenido a la wiki de M7_API_Opendata!

Documentació de la API

La API ens permet cercar uns índex dels punts dels vehicles electrics de Barcelona.

Tenemos las siguientes llamadas:

   * /api/codigoPostal/{codigoPostal}
   * /api/barrio/{barrio}

## codigoPostal

***
Al ser una llamada GET, los parámetros tienen que ir a la URL. Si fuera POST, irían añadidos en el cuerpo de la petición:

<table>
<tbody>
<tr>
<th colspan="3">Request</th>
</tr>
<tr>
<th colspan="3">GET /api/codigoPostal/{codigoPostal}</th>
</tr>
<tr>
<th>Param</th>
<th>Values</th>
<th>Description</th>
</tr>
<tr>
<td>cadena de cerca</td>
<td>string</td>
<td>Cadena de caràcters per la que buscar en els codis postal dels Punts </td>
</tr>
<tbody>
</table>

Aquesta response retorna les dades en format JSON, però podria tenir altres formats (XML, plain text): 

<pre>
$ curl localhost:8000/api/codigoPostal/8005
</pre>

## barrio

***

<table>
<tbody>
<tr>
<th colspan="3">Request</th>
</tr>
<tr>
<th colspan="3">GET /api/barrio/{barrio}</th>
</tr>
<tr>
<th>Param</th>
<th>Values</th>
<th>Description</th>
</tr>
<tr>
<td>cadena de cerca</td>
<td>string</td>
<td>Cadena de caràcters per la que buscar en els barris Punts </td>
</tr>
<tbody>
</table>

Per exemple, per buscar les dades del barri de Sants, podriem cercar pel string "Sants": 

<pre>
$ curl localhost:8000/api/barrio/Sants
</pre>