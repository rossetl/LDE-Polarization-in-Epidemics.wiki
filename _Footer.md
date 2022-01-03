## 03/01/22
### Lorenzo
- Aggiunto lo stato 'V': una persona in V non può diventare NV, mentre una persona in R può
- Spostata la parte di rewiring _prima_ della propagazione dell'epidemia nel layer fisico. In questo modo si ha subito una separazione del network di informazione che consente ai NV di spravvivere alla voter dynamics
- Aggiunta l'inizializzazione dell'info layer tramite SI. A una prima occhiata questo sembra influire abbastanza sul coefficiente di clustering medio del network dopo la simulazione
- Noto che variando `pol` con `pro`=0 non cambia molto in termini di prevalence. Invece sembra che se `pro`$\neq 0$ si hanno dei comportamenti interessanti