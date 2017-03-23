Actualmente tenemos la siguiente llamada a la API

<ul>
  <li>/api/distrito/{nombre}</li>
</ul>

<h2>Consultas de la API</h2>

<table>
 <tbody>
  <tr>
   <th colspan="3">Filtrar por distrito</th>
  </tr>
  <tr>
   <th colspan="3"> GET /api/distrito/{nombredistrito}</th>
  </tr>
  <tr>
   <th>Param</th>
   <th>Values</th>
   <th>Description</th>
  </tr>
  <tr>
   <td>{nombredistrito}</td>
   <td>String</td>
   <td>Nombre del distrito que queremos filtrar</td>
  </tr>
 </tbody>
</table>

<table>
 <tbody>
  <tr>
   <th colspan="3">Filtrar por barrio</th>
  </tr>
  <tr>
   <th colspan="3"> GET /api/barrio/{nombrebarrio}</th>
  </tr>
  <tr>
   <th>Param</th>
   <th>Values</th>
   <th>Description</th>
  </tr>
  <tr>
   <td>{nombrebarrio}</td>
   <td>String</td>
   <td>Nombre del barrioque queremos filtrar</td>
  </tr>
 </tbody>
</table>


<h2>Links</h2>
<ul>
<li><a href="https://github.com/aws2-18/Laravel-API/blob/master/routes/api.php">Api</a></li>
<li><a href="https://github.com/aws2-18/Laravel-API/blob/master/database/seeds/PuntsWifiSeeder.php">Seeder</a></li>
<li><a href="https://github.com/aws2-18/Laravel-API/blob/master/database/migrations/2017_13_11_000000_create_PuntsWifi_table.php">Migrations</a></li>
<li><a href="https://github.com/aws2-18/Laravel-API/blob/master/punts_wifi.csv">Archivo CSV</a></li>
</ul>