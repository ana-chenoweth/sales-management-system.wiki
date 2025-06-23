Problema

Al crear un superusuario mediante el comando:
```
python manage.py createsuperuser
```

El campo personalizado rol no se solicita en consola, y por lo tanto se le asigna automáticamente el valor por defecto definido en el modelo:

```
rol = models.CharField(max_length=10, choices=ROLES, default='cajero')
```

Esto provoca que incluso los superusuarios creados por consola tengan el rol de cajero, a pesar de tener permisos de administrador (is_superuser=True).

Crear un comando createsuperuser personalizado que incluya el campo rol

Puedes sobrescribir el comando createsuperuser creando un archivo en

```
usuarios/management/commands/createsuperuser.py
```

Ejemplo básico:

```python
from django.contrib.auth.management.commands.createsuperuser import Command as BaseCommand
from django.core.management.base import CommandError

class Command(BaseCommand):
    def add_arguments(self, parser):
        super().add_arguments(parser)
        parser.add_argument('--rol', type=str, help='Rol del usuario (admin, gerente, cajero)')

    def handle(self, *args, **options):
        rol = options.get('rol') or 'admin'
        if rol not in ['admin', 'gerente', 'cajero']:
            raise CommandError("Rol inválido. Debe ser uno de: admin, gerente, cajero")
        options['rol'] = rol
        super().handle(*args, **options)
```

