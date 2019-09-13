## Digital Emergency Exit

```js
(() => {
  const api = $('#list').dataTable().api()
  const asNumber = x => {
    const v = +x
    return v === 0 ? 0 : (v || null)
  }

  // Show all columns
  api.columns().visible(true)

  const entries = api.rows().nodes().toArray().map(row => {
    return {
      entryId: row.cells[0].textContent.trim(),
      url: row.cells[0].querySelector('a').href,
      team: row.cells[1].textContent.trim(),
      artist: row.cells[2].textContent.trim(),
      genre: row.cells[3].textContent.trim(),
      title: row.cells[4].textContent.trim(),
      impressions: asNumber(row.cells[5].textContent.trim()),
      total: asNumber(row.cells[6].textContent.trim()),
      median: asNumber(row.cells[7].textContent.trim()),
    }
  })

  copy({ $set: { entries } })
  console.log('Copied ' + result.length + ' entries')
})()
```

## PABAT! 2019~2017 seasons

```js
(() => {
  const asNumber = x => {
    const v = +x
    return v === 0 ? 0 : (v || null)
  }

  const entries = [...document.querySelectorAll('.pabat_readform_list_box')]
    .map(el => {
      const m = el.querySelector('.pabat_readform_list_title_score_n_appeal')
        .textContent
        .replace(/\s+/g, ' ')
        .match(/impre : (\S+) \| median : (\S+) \| total : (\S+)/)
      return {
        entryId: el.querySelector('.pabat_readform_list_title_name a').href.match(/num=(\d+)/)[1],
        url: el.querySelector('.pabat_readform_list_title_name a').href,
        title: el.querySelector('.pabat_readform_list_title_name').textContent.trim(),
        artist: el.querySelector('.pabat_readform_list_artist').textContent.trim(),
        genre: el.querySelector('.pabat_readform_list_genre').textContent.trim(),
        impressions: asNumber(m && m[1]),
        total: asNumber(m && m[3]),
        median: asNumber(m && m[2]),
      }
    })

  copy({ $set: { entries } })
  console.log('Copied ' + entries.length + ' entries')
})()
```