FROM mysql:8.4

# Les scripts de ce dossier sont exécutés au premier démarrage
# (uniquement quand le volume /var/lib/mysql est vide)
COPY gestion_produits.sql /docker-entrypoint-initdb.d/01-gestion_produits.sql
