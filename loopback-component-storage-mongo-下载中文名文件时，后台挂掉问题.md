进入 "node_modules > loopback-component-storage-mongo > lib"，打开 "index.js" 文件，在 "232行" 处，
注释掉 "res.set('Content-Disposition', "attachment; filename=\"" + file.filename + "\"");" 
加上：
res.attachment(file.filename);
或
function encodeRFC5987ValueChars(str) {
      return encodeURIComponent(str).
      // Note that although RFC3986 reserves "!", RFC5987 does not,
      // so we do not need to escape it
      replace(/['()]/g, escape). // i.e., %27 %28 %29
      replace(/\*/g, '%2A').
      // The following are not required for percent-encoding per RFC5987,
      // so we can allow for a little better readability over the wire: |`^
      replace(/%(?:7C|60|5E)/g, unescape);
    }
    res.set('Content-Disposition', "attachment; filename*=utf-8" + encodeRFC5987ValueChars(file.filename) + "\"");
// 如果是 "视频、音频" 文件，播放无法快进时，加上：
res.set('Accept-Ranges', 'bytes');

