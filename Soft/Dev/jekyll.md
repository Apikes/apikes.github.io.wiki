# Ссылки
https://jekyllrb.com

# Установка
## Windows 
https://jekyllrb.com/docs/installation/windows/
1. Установка [Ruby+Devkit](https://rubyinstaller.org/downloads/)  Имя папки должно содержать латиницу и не иметь пробелы. Programm File для установки не подходит.
2. Открыть PowerShell под Администратором. `gem install jekyll bundler`, `jekyll -v`
3.   Создать-перейти в нужную корневую папку для сайтов
```
$ jekyll new my-site

~ $ cd my-site

~/my-site $ bundle exec jekyll serve
```
Перейти в браузере по указанному адресу  <http://localhost:4000>

# Использование
# Ошибки
При запуске `bundle exec jekyll serve`
**Ошибка:**
```C:/Ruby30-x64/lib/ruby/gems/3.0.0/gems/jekyll-4.2.1/lib/jekyll/commands/serve/servlet.rb:3:in `require': cannot load such file -- webrick (LoadError)```
**Решение: **
`bundle install`
`bundle add webrick`

# Дополнения
## Подсветка синтаксиса
Тема использует CSS Pygments, созданный [@richleland](https://github.com/richleland).  Если вы хотите изменить стили выделения, просто загрузите другой CSS или создайте свой собственный [Jekyll docs](https://jekyllrb.com/docs/liquid/tags/#stylesheets-for-syntax-highlighting).
Скачать и посмотреть [примеры использования](http://jwarby.github.io/jekyll-pygments-themes/languages/javascript.html)
## Коментарии
[комментарии Github](https://habr.com/ru/post/327424/)
[disqus](https://disqus.com) веб-сервис, предоставляющий возможность импорта интернет-обсуждений и комментариев на сайт пользователя. Сервис использует свою социальную сеть, что упрощает комментирование на сайтах, использующих его.