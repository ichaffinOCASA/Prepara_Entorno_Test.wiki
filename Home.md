Welcome to the Prepara_Entorno_Test wiki!

# Documentación de la Aplicación de Conexión a SQL Server
## Descripción General
Esta aplicación Streamlit proporciona una interfaz web para interactuar con bases de datos SQL Server en un entorno de TEST. Permite:
* Establecer conexiones seguras a SQL Server
* Explorar bases de datos y tablas disponibles
* Insertar nuevos registros en tablas con validaciones
* Mantener un registro de auditoría de todas las operaciones

Aplicar reglas de validación configurables

Requisitos del Sistema
* Python 3.7+
* Streamlit
* PyODBC
* PyYAML
* Pandas

Configuracion Inicial: 
# Importaciones
* import streamlit as st
* import pyodbc
* import datetime
* import os
* import json
* import pandas as pd
* import yaml

# Configuración básica
* datetime_format = "%Y-%m-%d %H:%M:%S.%f"
* ruta_log = "log.json"
* ruta_validaciones = "validaciones.yml"
* st.set_page_config(page_title="App SQL Server", layout="wide")
* st.title("🔗 Conexión a SQL Server - Entorno TEST")

***

## 2. Variables de Sesión
La aplicación utiliza variables de sesión de Streamlit para mantener el estado:

###  python
*  if "conn" not in st.session_state:
      `st.session_state.conn = None`
*  if "cursor" not in st.session_state:
     `st.session_state.cursor = None`
*  if "database" not in st.session_state:
     `st.session_state.database = None`
*  if "tables" not in st.session_state:
      `st.session_state.tables = []`
*  if "connected" not in st.session_state:
     `st.session_state.connected = False`