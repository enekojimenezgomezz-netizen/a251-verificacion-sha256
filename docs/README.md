# A251 · Verificación de integridad con SHA-256

Práctica realizada en Windows con PowerShell. El intercambio de los archivos de texto y su manifiesto se realiza mediante un pendrive.

## 1. Creación de los archivos y cálculo de las huellas

Guardé mi nombre y mis dos apellidos en tres archivos UTF-8. Después generé el manifiesto original.

```powershell
New-Item -ItemType Directory -Force .\work\a251-hash | Out-Null
Set-Location .\work\a251-hash
Set-Content -Encoding utf8NoBOM .\nombre.txt 'Eneko'
Set-Content -Encoding utf8NoBOM .\apellido1.txt 'Jiménez'
Set-Content -Encoding utf8NoBOM .\apellido2.txt 'Gómez'
Get-FileHash -Algorithm SHA256 .\nombre.txt, .\apellido1.txt, .\apellido2.txt |
    ForEach-Object { "$($_.Hash.ToLowerInvariant())  $(Split-Path $_.Path -Leaf)" } |
    Set-Content -Encoding ascii .\firmas.sha256
Get-Content .\firmas.sha256
```

![Creación de los archivos y cálculo de sus huellas](capturas/01-creacion-y-huellas.png)

**Ejercicio 1. Creación de documentos y huellas originales**

## 2. Intercambio y auditoría por USB

Copié el lote al pendrive «USB Eneko» y añadí un espacio al final del primer apellido en la copia de `apellido1.txt`. El manifiesto de la copia conserva las tres huellas originales.

Desde la carpeta de la práctica, los comandos para copiar, modificar y comprobar mi lote fueron los siguientes.

```powershell
$destino = 'D:\A251-para-compartir'
New-Item -ItemType Directory -Path $destino | Out-Null
$archivos = 'nombre.txt', 'apellido1.txt', 'apellido2.txt', 'firmas.sha256'
foreach ($archivo in $archivos) {
    Copy-Item -LiteralPath (Join-Path '.\work\a251-hash' $archivo) -Destination $destino
}
Set-Content -Encoding utf8NoBOM -LiteralPath (Join-Path $destino 'apellido1.txt') -Value 'Jiménez '
& .\outputs\Verificar-A251.ps1 -Carpeta $destino | Format-List
```

La comprobación de mi propio lote produjo estos resultados.

| Archivo | SHA-256 original | Resultado en mi USB |
| --- | --- | --- |
| nombre.txt | c58acdb1e385a7367f5013264d2880be18a1a022d49eecd276c2b7615400a316 | OK |
| apellido1.txt | ed19123621bb24e1608f19e88665cfa299eceb5092fb85897cf4ad6a6da57dc3 | MODIFICADO |
| apellido2.txt | 107032123d4bfcfcd024af2a475bb60104cbeb4b1269ee6c1b785b601a49aab6 | OK |

Copié los cuatro archivos del lote de Nicora desde `D:\a251-hash` a `work\a251-recibidos`. Ejecuté la comprobación desde la carpeta de la práctica.

```powershell
$archivos = 'nombre.txt', 'apellido1.txt', 'apellido2.txt', 'firmas.sha256'
foreach ($archivo in $archivos) {
    Copy-Item -LiteralPath (Join-Path 'D:\a251-hash' $archivo) -Destination .\work\a251-recibidos
}
& .\outputs\Verificar-A251.ps1 -Carpeta .\work\a251-recibidos | Format-List
```

Cada comparación muestra el archivo, la huella registrada, la huella calculada y el resultado. Una coincidencia indica que los bytes corresponden a la huella registrada. Una discrepancia permite detectar el archivo alterado. Para conocer el cambio exacto hay que contrastarlo con el compañero.

| Archivo | SHA-256 esperado | SHA-256 calculado | Resultado |
| --- | --- | --- | --- |
| nombre.txt | `6418afaf1d0b609d5df4538b8e403955e1b6626a6e36f4dce4b7d1cac92b7f83` | `6418afaf1d0b609d5df4538b8e403955e1b6626a6e36f4dce4b7d1cac92b7f83` | OK |
| apellido1.txt | `e0bc472e31d3d465abbeb0c4fb226873a04399f7707ac0fe21d3526966878b3d` | `8ee67ba54022fcecacaeadff322874f660e03228e58c46f7adb915117b58ff31` | MODIFICADO |
| apellido2.txt | `613ce65d728f7d0c9768b80e740308ae6c40b7d191ca46dab50d54fe68806d9c` | `613ce65d728f7d0c9768b80e740308ae6c40b7d191ca46dab50d54fe68806d9c` | OK |

El único archivo alterado fue `apellido1.txt`. El texto recibido acaba en `0` (byte `30` en hexadecimal). Al cambiar ese byte por `o` (`6F`) en memoria, conservando el salto de línea, recuperé exactamente la huella registrada en el manifiesto.

```powershell
$ruta = (Resolve-Path .\work\a251-recibidos\apellido1.txt).Path
$bytes = [IO.File]::ReadAllBytes($ruta)
[Convert]::ToHexString($bytes)
$bytes[-3] = 0x6F
[Convert]::ToHexString([Security.Cryptography.SHA256]::HashData($bytes)).ToLowerInvariant()
```

La comprobación identifica el cambio de la última letra `o` por el dígito `0`. Queda pendiente contrastarlo verbalmente con Nicora.

![Verificación del lote de Nicora](capturas/02-verificacion-nicora.png)

**Ejercicio 2. El «archivo infiltrado» (auditoría por parejas)**

## 3. Verificación de Ventoy para Windows

Se descargó `ventoy-1.1.19-windows.zip` desde la publicación del proyecto y se comparó con la huella publicada por Ventoy. [Descargas y huellas oficiales](https://www.ventoy.net/en/download.html)

```powershell
curl.exe -fsSL -o .\work\ventoy-1.1.19-windows.zip https://github.com/ventoy/Ventoy/releases/download/v1.1.19/ventoy-1.1.19-windows.zip
$oficial = '08c5b2ffabcb81da89eb24fc3607842cb58ada3ee67579f16682208aef685b00'
$calculada = (Get-FileHash -Algorithm SHA256 .\work\ventoy-1.1.19-windows.zip).Hash.ToLowerInvariant()
$calculada
$calculada -eq $oficial
```

La huella calculada fue `08c5b2ffabcb81da89eb24fc3607842cb58ada3ee67579f16682208aef685b00`. La comparación dio `True`, por lo que el ZIP descargado coincide con la referencia oficial.

![Comparación del SHA-256 de Ventoy con la huella oficial](capturas/03-verificacion-ventoy.png)

**Ejercicio 3. Verificación real de una utilidad ligera de sistemas**

## Conclusión

SHA-256 permite verificar la integridad de una copia transferida por USB o de una descarga. Un cambio tan pequeño como un espacio final altera la huella del archivo. Para verificar una descarga, la referencia debe proceder del desarrollador.
