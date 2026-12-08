# Projet IPS	
```
calcule l'IPS pour le secteur ou se trouve un lycée ou un collège
```


## Les données
```
Deux fichiers csv: ips-colleges-rhone et ips-lycees-rhone
indice de position sociale (IPS) des collèges et des lycées du Rhône (DEPP, data.education.gouv.fr, Licence Ouverte 2.0
```
## Installer
```

uv venv
uv pip install -r requirements.txt
```


## Lancer
```
uv run python main.py
```
```
     niveau  etablissements  ips_moyen  ips_median  ips_min  ips_max
0  collèges             173      110.8       110.5     69.1    154.1
1    lycées             115      112.1       114.7     69.6    153.3
```

## Résultats
```
| Niveau   | Établissements | IPS moyen | IPS médian | IPS min | IPS max |
|-----------|---------------|-----------|------------|---------|---------|
| collèges | 173 | 110.8 | 110.5 | 69.1 | 154.1 |
| lycées   | 115 | 112.1 | 114.7 | 69.6 | 153.3 |
```


