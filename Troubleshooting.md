If you encounter issues with the Hexo Advanced Image Optimizer Plugin, consider the following steps to diagnose and resolve them:

- **Images Not Processed**:
  - Ensure the plugin is installed correctly by running one of the installation commands.
  - Check for `exclude_domains` in `_config.yml` or front-matter that might skip certain images.

- **Incorrect Filenames**:
  - Verify the `filename` setting in `_config.yml` or front-matter.
  - If using the page-title default, ensure posts have a `title` in their front-matter.

- **CDN Errors**:
  - Confirm that the `cdn_server` (e.g., `images.weserv.nl`) supports the configured options. Refer to the CDN’s documentation: https://images.weserv.nl/.
  - Check for invalid configuration values, as they may be ignored by the CDN.

- **WebP Not Working**:
  - Set `use_webp: true` in `_config.yml` or front-matter.
  - Ensure the browser supports WebP.
  - Verify that `output_format: webp` is set correctly for specific images.

For additional help or feature requests, please open an issue on the [plugin’s GitHub repository](https://github.com/HSinghHira/hexo-adv-img-optimizer) or contact the maintainer.