
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<meta name="author" content="DIEGO ELOY RODRIGUEZ PEREZ">
	<meta name="description" content="Este es un ejericio basado en el examen del proximo dia">
	<meta name="date" content="11/11/2019">
	<meta name="generator" content="SublimeText">
	<title>EJERCICIO TOCHO </title>
</head>
<body>

<style type="text/css">
	#tabla{
		color: green;
		background-color:#FAAC58;
	}
</style>


	<table id="tabla" border="0" width="" height="">

		
		<tr>
			<th colspan="2">FORMULARIO</th>
		</tr>

		<tr>
			<td>
				<fieldset>
					<legend>Datos del Cliente</legend>
					<label for="email">Correo Electronico:</label><br>	
					<input type="email" name="email" placeholder="email"><br>
					<label for="password">Contraseña</label><br>
					<input type="password" name="password" maxlength="6"><br>	
					<label>(Longitud minima 6 caracteres)</label>
				</fieldset>
			</td>
			<td>
				<fieldset>
					<legend>Tipo de Cliente</legend>
					<form name="cli">
					<input id="cli" type="radio" name="cli">Particular<br>
					<input id="cli" type="radio" name="cli">Asociacion<br>
					<input id="cli" type="radio" name="cli">Empresa<br>
					</form>
				</fieldset>

			</td>
		</tr>
		<tr>
			<td colspan="2"><strong>Paso 2. Pedido</strong></td>
		</tr>

		<tr>
			<td>
				<fieldset>
					<legend>Datos del Producto</legend>
					Producto
					<select id="Producto">
						<optgroup label="Armaduras">
							<option>AR001 Oro Reluciente</option>
							<option>AR002 Plata Pulida</option>
							<option>AR003 Bronce Reforzado</option>
						</optgroup>
						<optgroup label="Extras">
							<option>EX001 Escudo</option>
							<option>EX002 Invisibilidad</option>
						</optgroup>
					</select>
				</fieldset>
			</td>

			<td>
				<fieldset>
					<legend>Informacion de Interes</legend>
					Comentarios<br>
					<textarea cols="35" rows="4"></textarea><br>
					<input type="checkbox" name="checkbox">Acepto recibir informacion publicitaria<br>
				</fieldset>
			</td>
		</tr>

		<tr>
			<td>
				<fieldset>
					<legend>Datos de Envio</legend>
					Direccion<br>
					<input type="text" name="Direccion" maxlength="30"><br>
					<label>Ciudad</label><br>
					<input type="text" name="Ciudad"><br>
					<label>Codigo Postal</label><br>
					<input type="text" name="CP" maxlength="5">
				</fieldset>
			</td>

			<td>
				<fieldset>
					<legend>Datos Bancarios</legend>
					Nombre de la Entidad:
					<input type="text" name="Banco"><br>
					Numero de cuenta:
					<input type="text" name="Numero de cuenta">
				</fieldset>
			</td>
		</tr>
	</table>





	<form name="prueba"
	oninput="z.value=parseInt(prueba.value)">


		<input type="range" name="prueba" min="0" max="100">
		<output name="zºº	1++º1+">
			
		</output>

	</form>

</body>
</html>