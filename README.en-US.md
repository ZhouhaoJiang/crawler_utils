

# Scraper Tool Practice Project
**This project is for learning and reference only. Do not use it for commercial purposes.**  
This project is developed based on the DrissionPage framework.  
Currently supports scraping Xiaohongshu (Little Red Book) articles with specified keywords.  

DrissionPage framework link: [https://drissionpage.cn/](https://drissionpage.cn/)
## Usage
Project configurations are in `config.py`
1. Get cookie
```bash
python main.py --cookie get_red_book_cookie
```
2. Scrape articles with specified keywords
```angular2html
python main.py -t red_book -k 爬虫
```

Example screenshot:  
![demo.png](img%2Fdemo.png)
