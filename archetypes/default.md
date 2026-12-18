+++
date = '{{ .Date }}'
draft = false
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
[params]
  featured_image = ''
  background_image = ''
  [seo]
    title = '' #custom title (optional)
    description = '' # ustom description (recommended)
    canonical = '' #custom canonical URL (optional)
    robots = 'noindex' #custom robot tags (optional)
  [author]
    name = ''
+++
