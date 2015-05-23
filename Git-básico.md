Para este proyecto vamos a tener que aprender a usar git.

El flujo de trabajo que vamos a usar es que cada uno haga un Fork del repo del makespace en su propio github, trabaje desde ahí y mande los cambios a makespace cuando alcancen hitos, siendo:

downstream: makespace --> tu repo --> tu equipo

upstream: tu equipo --> tu repo --> makespace


Como empezar a colaborar:

-0 crea una cuenta de github si no la tienes.

-Haz un **fork del repo de Jarvis en tu repo**, esto se hace con el botón de Fork que aparece cuando visitas el repo de jarvis.
Esto tomara una foto de como esta el repo cuando le das a Fork y te lo copia en tu repo.

-**Clona tu repo en tu pc** de trabajo :
git clone https://github.com/TuUsuario/Jarvis

-**Trabajas en las carpetas locales** y haces cambios, creando genialidades libres de bugs.

-Cuando quieres **salvar los cambios en tu git local** (en tu equipo):
git add --all       (activa el seguimiento en todos los archivos añadidos)

git commit -a    (hace el commit local de los cambios, abre una ventana de editor en la que obligatoriamente tienes que escribir un resumen, si no no te deja hacer commit)

-Para **mandar esos cambios locales a tu repo** de github:
git push  (pedirá user y pass de github)

-Para **mandar esos cambios de tu repo al repo de makespace**:
Boton de pull request cuando visitas el repo de makespace en github

-**Otro colaborador con permisos de escritura revisara tu pull request** y lo integrara en el repo si todo esta correcto.



((Incluir otro apartado con el pull request inverso para syncronizar los cambios nuevos al repo de makespace en los repos locales makespace --> tu repo))

