Welcome to the Datathon wiki!

Reto 3 Estratificación del dengue en el departamento del Cauca.

Presentación grupo 20

Maritza Buitrago

Yan Sebastián Hoyos Cataño

Maria Alejandra Yépez Miranda

Juan Pablo Pajaro

Jorge Suárez

"""
import warnings
warnings.filterwarnings("ignore")

import xarray as xr
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import folium  #needed for interactive map
from folium.plugins import HeatMap
%matplotlib inline
sns.set()

#Read Datasets
ento_2 = pd.read_csv('entomologico_clean2.csv', sep=';',
                     dtype = { 
                'verbatimElevation': 'string'
                })
cases = pd.read_csv('cases_clean.csv')
miranda = pd.read_csv('datos_MIRANDA.csv')
patia = pd.read_csv('datos_PATIA.csv')
piamonte = pd.read_csv('datos_PIAMONTE.csv')


#ento_2 = pd.read_csv('entomologico_clean2.csv', sep=';')
ent_df2 = ento_2.drop(['id', 'locality', 'higherClassification', 'genus', 'subgenus', 'specificEpithet', 'vernacularName'], axis = 1)
ent_df2.head(10)

dengue = ent_df2[ent_df2['scientificName'] == 'Aedes aegypti']
corr = dengue.corr()
corr.style.background_gradient(cmap = 'GnBu').set_precision(2)

sns.set_style("whitegrid")
plt.figure(figsize = (10,5))
sns.barplot( x= 'county', y = 'individualCount', hue = 'scientificName', data = ent_df2, palette='crest')
plt.title('Municipio por conteo de especímenes', fontdict={'fontsize':20});

sns.set_style("whitegrid")
plt.figure(figsize = (10,5))
sns.scatterplot( x= 'Hembras', y = 'Machos', hue = 'county', data = ent_df2, palette='crest')
plt.title('Especímenes por Municipio', fontdict={'fontsize':20});

my_zip = zip(ent_df2['decimalLatitude'], ent_df2['decimalLongitude'], ent_df2['individualCount'])
list_of_my_zip = list(my_zip)
hm_layer = HeatMap(list_of_my_zip,
                   min_opacity=0.5,
                   radius=8,
                   blur=10, 
                 )

folium_map = folium.Map()
cauca = [2.45, -76.62] #latitud y longitud del cauca
folium_map = folium.Map(location=cauca, tiles='OpenStreetMap')
folium_map.add_child(hm_layer)
print('DISTRIBUCIÓN DE ESPECÍMENES HEMBRAS POR MUNICIPIO')
folium_map


cases_df = cases.drop(['OBJECTID', 'Loc_name', 'Proceso', 'Match_addr', 'fec_consulta', 'ini_sintomas'], axis = 1)
dict_ge = {1 : 'Indígena',
           2 : 'Rom o Gitano',
           3 : 'Raizal',
           4 : 'Palenquero',
           5 : 'Afrocolombiano',
           6 : 'Otro'}
cases_df['Grupo_etnico'] = cases_df['Pertenencia etnica'].replace(dict_ge)
cases_df.head()

sns.set_style('whitegrid')
plt.figure(figsize = (8,8))
colors = sns.color_palette('crest')
x = cases_df.groupby('Grupo_etnico').size().sort_values(ascending=False)
labels= x.index.tolist()
plt.pie(x= x , colors = colors, autopct='%.2f%%')
plt.title('Casos de Dengue por grupo etnico', fontdict={'fontsize':20})
plt.legend(labels, title='Grupo Étnico', loc="upper right", bbox_to_anchor=(1, 0, 0.2, 1))
plt.show()

sns.set_style('whitegrid')
plt.figure(figsize = (8,8))
colors = sns.color_palette('crest')
x = cases_df.groupby('Sexo').size().sort_values(ascending=False)
labels= x.index.tolist()
plt.pie(x= x , colors = colors, autopct='%.2f%%')
plt.title('Casos de Dengue por grupo etnico', fontdict={'fontsize':20})
plt.legend(labels, title='Grupo Étnico', loc="upper right", bbox_to_anchor=(1, 0, 0.2, 1))
plt.show()

my_zip2 = zip(cases_df['Latitud'], cases_df['Longitud'])
list_of_my_zip2 = list(my_zip2)
hm_layer2 = HeatMap(list_of_my_zip2,
                   min_opacity=0.5,
                   radius=8,
                   blur=10, 
                 )

folium_map = folium.Map()
cauca = [2.45, -76.62] #latitud y longitud del cauca
folium_map = folium.Map(location=cauca, tiles='OpenStreetMap')
folium_map.add_child(hm_layer2)
print('DISTRIBUCIÓN DE CASOS DE DENGUE POR MUNICIPIO')
folium_map

df_miranda = miranda.drop(['Índice de calor (°C)'], axis = 1)
df_miranda['locationID'] = 'CO:19455'
df_patia = patia.drop(['Índice de calor (°C)'], axis = 1)
df_patia['locationID'] = 'CO:19532'
df_piamonte = piamonte.drop(['Índice de calor (°C)'], axis = 1)
df_piamonte['locationID'] = 'CO:19533'
df_met = pd.concat([df_miranda, df_piamonte, df_patia])
df_met


ent_df2 = ent_df2.rename(columns = {'eventDate' : 'Fecha'})
merge_df = pd.merge(ent_df2, df_met, how='left',on=['locationID', 'Fecha'])
merge_df = merge_df.fillna(0)
merge_df['verbatimElevation'] = merge_df['verbatimElevation'].str.replace(' m', '')
merge_df['verbatimElevation'] = merge_df['verbatimElevation'].astype(int)
merge_df

sns.set_style("whitegrid")
plt.figure(figsize = (10,5))
sns.scatterplot( x= 'individualCount', y = 'verbatimElevation', hue = 'scientificName', data = merge_df, palette='crest')
plt.title('Especímenes por Altura', fontdict={'fontsize':20})
plt.xticks(rotation=90);
"""