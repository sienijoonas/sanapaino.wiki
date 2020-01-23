
### Oman taksonomian kanssa tyoskentely
```
$terms = get_post_terms($post->ID, 'tax_news');
$category = $terms[0]->name;
```

```
wp_get_post_terms(); // muuten sama, mutta ei kayta valimuistia
```

### Paivamaaran kanssa tyoskentely
```
$post_date = $post->post_date;
$post_year = date("Y", strtotime($post_date));
$post_month = date("m", strtotime($post_date));
$post_day = date("j", strtotime($post_date));
```

### Postauksen tiedot näkyviin
```
<?php
    global $post;
    print_r($post)
?>
```