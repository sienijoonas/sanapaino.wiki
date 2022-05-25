
### Oman taksonomian kanssa tyoskentely
```php
$terms = get_post_terms($post->ID, 'tax_news');
$category = $terms[0]->name;
```

```php
wp_get_post_terms(); // muuten sama, mutta ei kayta valimuistia
```

### Paivamaaran kanssa tyoskentely
```php
$post_date = $post->post_date;
$post_year = date("Y", strtotime($post_date));
$post_month = date("m", strtotime($post_date));
$post_day = date("j", strtotime($post_date));
```

Jos Archive-sivulla on kaksi postausta samalla päiväyksellä, vain toisen päiväys näytetään, jos käytössä on `the_date()`. Vaihtoehtona `the_time()`, jolla ko. ongelmaa ei esiinny:

```php
the_time('Y.m.d')
```

[Lisätietoja](https://wpza.net/the_date-not-always-working-on-archive-page/
)

### Postauksen tiedot näkyviin
```php
<?php
    global $post;
    print_r($post)
?>
```