Once installed, the Hexo Advanced Image Optimizer Plugin automatically converts all image URLs to CDN URLs. For example:

- Original markdown:
  ```md
  ![Image Caption](https://wsrv.nl/lichtenstein.jpg)
  ```
  Converted to:
  ```md
  ![Image Caption](https://images.weserv.nl/?url=https://wsrv.nl/lichtenstein.jpg)
  ```

- Local image URLs are also converted. For example:
  ```md
  ![Image Caption](/img/anti996.png)
  ```
  Rendered as:
  ```md
  ![Image Caption](https://images.weserv.nl/?url=https://example.com/img/anti996.png)
  ```
  where `https://example.com` is the URL of your blog set in `_config.yml`.

The plugin processes markdown images, cover images, CSS background images, and `<object>` tags, ensuring optimized delivery across your site.