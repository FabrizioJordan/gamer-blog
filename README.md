# Blog de Fabricio Jordán
[fabriziojordan.github.io](htpps://fabriziojordan.github.io)


Como ejecutar?

Jekyll con:

bundle exec jekyll serve --livereload


Tailwind:

npx.cmd @tailwindcss/cli -i ./assets/css/tailwind.input.css -o ./assets/css/tailwind.css --watch


Desde ahora:

npm.cmd run dev:jekyll    :       bundle exec jekyll serve --livereload 
npm.cmd run dev:tailwind      :         tailwindcss -i ./assets/css/tailwind.input.css -o ./assets/css/tailwind.css --watch
npm.cmd run dev         :           concurrently -k -n JEKYLL,TAILWIND \"npm:dev:jekyll\" \"npm:dev:tailwind\"

USAR EL ULTIMO PARA EJECUTAR LOS DOS



Como es para usar git?

git status
git add .
git commit -m "Descripción de los cambios"
git push
