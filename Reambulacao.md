Scripts relacionados diretamente com a reambulação. 

## exportacao_geopackage_reambula.py

Script para exportar um esquema da base para geopackage. São necessários a conexão, o nome do esquema a ser exportado e o shapefile de uma folha topográfica que será usado para fazer o recorte da base. Todas as camadas serão recortadas pelo limite dessa folha topográfica. O script exporta, no caso de camadas com atributos do tipo vetor (array), esses atributos entre colchetes. Atributos do tipo array surgiram na EDGV 3.0, sendo que um exemplo de preenchimento é o do tipoilha: {1,3} ou {}, no caso de atributo não preenchido. É importante manter esse padrão de preenchimento para que o script de [[importação|Reambulacao#geopackage_banco_qgispy]] funcione corretamente. 

https://github.com/marcelgaucho/scripts-qgis3/wiki/Reambulacao#appendfeaturestolayerpy

## geopackage_banco_qgis.py 

Script para importar um geopackage trabalhado na reambulação para o banco. Os parâmetros de entrada são a conexão, o esquema alvo e o geopackage.

## AppendFeaturesToLayer.py

Este script não é executado diretamente, mas é necessário tê-lo, porque ele é invocado de dentro do script de [[importação|Reambulacao#geopackage_banco_qgispy]]. Esse script foi aproveitado do plugin [Append Features to Layer](https://github.com/gacarrillor/AppendFeaturesToLayer).





