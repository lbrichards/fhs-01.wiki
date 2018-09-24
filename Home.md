Welcome to the fhs-01 wiki!
こちらのウィキには、プログラミングの学習を役立つコメント、メモ、アドバイスなどを書き見ましょう。

Markdownテスト：
python```
import sys
import calendar

year = 2013

for month in range(1, 13):
    last_sunday = max(week[-1] for week in calendar.monthcalendar(year, month))
    print('{}-{}-{:2}'.format(year, calendar.month_abbr[month], last_sunday))    
```


