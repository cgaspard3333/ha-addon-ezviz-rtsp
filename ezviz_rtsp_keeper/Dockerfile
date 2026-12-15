ARG BUILD_FROM
FROM $BUILD_FROM

# Seul le client LAN de pyezvizapi est utilisé : il n'a besoin que de pycryptodome
# (les autres dépendances servent au cloud EZVIZ, d'où --no-deps).
# servicesSwitch (lecture/écriture du RTSP) est publié sur PyPI depuis la 2.0.0 ;
# version testée avec la C3X le 15/12/2026 (lecture servicesSwitch OK).
RUN pip install --no-cache-dir pycryptodome \
 && pip install --no-cache-dir --no-deps "pyezvizapi==2.9.1" \
 && find /usr/local/lib -name '__pycache__' -prune -exec rm -rf {} +

COPY run.py /run.py
CMD ["python3", "-u", "/run.py"]
