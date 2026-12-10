---
title: "DataTransferItem: webkitGetAsEntry()"
short-title: webkitGetAsEntry()
slug: Web/API/DataTransferItem/webkitGetAsEntry
l10n:
  sourceCommit: 565501caace6d4fbcb9c9b3d8cbf7b03145abbf5
---

{{APIRef("HTML Drag and Drop API")}}

当{{domxref("DataTransferItem")}}是文件时，**`webkitGetAsEntry()`**方法返回一个表示该项目的{{domxref("FileSystemFileEntry")}}或{{domxref("FileSystemDirectoryEntry")}}。如果该项目不是文件，则返回`null`。

在拖拽操作的过程中，只在{{domxref("HTMLElement/dragstart_event", "dragstart")}}和{{domxref("HTMLElement/drop_event", "drop")}}事件的处理函数中此方法能读取数据，因为只有在这些时机，拖拽数据存储才可读。从其他任何拖拽事件中调用此方法都会返回`null`。详见[Reading the drag data store](/zh-CN/docs/Web/API/HTML_Drag_and_Drop_API/Drag_data_store#reading_the_drag_data_store)。

> [!NOTE]
> 目前，在包括Firefox在内的非WebKit浏览器中，此方法被实现为`webkitGetAsEntry()`；它在未来可能被更名为`getAsEntry()`，所以你应该防御性地编码，查找这两者。

## 语法

```js-nolint
webkitGetAsEntry()
```

### 参数

无。

### 返回值

一个派生自{{domxref("FileSystemEntry")}}的对象，描述了被拖拽并放置的项目。它可能是{{domxref("FileSystemFileEntry")}}或者{{domxref("FileSystemDirectoryEntry")}}。如果被放置的项目不是文件，或者{{domxref("DataTransferItem")}}对象不在只读或读写模式，此方法会终止并返回`null`。

## 示例

本示例创建了一个放置区域，该区域会在响应{{domxref("HTMLElement/drop_event", "drop")}}事件时扫描被放置的文件和目录，以及输出分层的目录列表。

### HTML

HTML创建了放置区域本身，它是一个ID为`"dropzone"`的{{HTMLElement("div")}}元素，加上一个ID为`"listing"`的无序列表元素。

```html
<p>拖拽文件和/或者目录到下面的方框！</p>

<div id="dropzone">
  <div id="boxtitle">拖拽文件到此处</div>
</div>

<h2>目录树:</h2>

<ul id="listing"></ul>
```

### CSS

此处显示示例使用的样式。

```css
#dropzone {
  text-align: center;
  width: 300px;
  height: 100px;
  margin: 10px;
  padding: 10px;
  border: 4px dashed red;
  border-radius: 10px;
}

#boxtitle {
  display: table-cell;
  vertical-align: middle;
  text-align: center;
  color: black;
  font:
    bold 2em "Arial",
    sans-serif;
  width: 300px;
  height: 100px;
}

body {
  font:
    14px "Arial",
    sans-serif;
}
```

### JavaScript

首先来观察递归的`scanFiles()`函数。该函数接受的输入包括：一个{{domxref("FileSystemEntry")}}（`item`参数），表示文件系统中的一个条目，它将被扫描并处理；还有一个元素（`container`参数），内容列表将要被插入这个元素中。

> [!NOTE]
> 要读取目录中的所有文件，需要反复调用`readEntries`，直到返回空数组为止。在基于 Chromium 的浏览器中，下面的示例最多只会返回 100 个条目。

```js
let dropzone = document.getElementById("dropzone");
let listing = document.getElementById("listing");

function scanFiles(item, container) {
  let elem = document.createElement("li");
  elem.textContent = item.name;
  container.appendChild(elem);

  if (item.isDirectory) {
    let directoryReader = item.createReader();
    let directoryContainer = document.createElement("ul");
    container.appendChild(directoryContainer);
    directoryReader.readEntries((entries) => {
      entries.forEach((entry) => {
        scanFiles(entry, directoryContainer);
      });
    });
  }
}
```

`scanFiles()`首先创建一个新{{HTMLElement("li")}}元素来表示正在扫描的项目，将项目的名称作为此元素的文本内容插入，然后将其追加到容器`container`中。稍后将会看到，在这个示例中容器始终是列表元素。

在当前项目`item`加入列表后，检查此项目的{{domxref("FileSystemEntry.isDirectory", "isDirectory")}}属性。如果它是一个目录，我们需要递归地进入此目录。第一步是创建一个{{domxref("FileSystemDirectoryReader")}}来处理对目录内容的获取。这一步通过调用`item`的{{domxref("FileSystemDirectoryEntry.createReader", "createReader()")}}方法完成。之后新建一个{{HTMLElement("ul")}}并追加到父列表中，这个新列表将会包含目录中在该列表内的那些内容。

之后，调用{{domxref("FileSystemDirectoryReader.readEntries", "directoryReader.readEntries()")}}来读入目录中的所有条目。这些条目会依次地、分别地被传入递归的`scanFiles()`调用来处理。其中的所有文件都会被插入到列表中；其中的所有目录都会被插入到列表中，并在下方加上一个新的列表层级，新层级同理。

接下来是事件处理函数。首先，阻止对{{domxref("HTMLElement/dragover_event", "dragover")}}事件的默认处理，这样我们的放置区域才能接受放置：

```js
dropzone.addEventListener("dragover", (event) => {
  event.preventDefault();
});
```

而包揽一切的那个事件处理函数，当然属于{{domxref("HTMLElement/drop_event", "drop")}}事件：

```js
dropzone.addEventListener("drop", (event) => {
  let items = event.dataTransfer.items;

  event.preventDefault();
  listing.textContent = "";

  for (const item of items) {
    const entry = item.webkitGetAsEntry();

    if (entry) {
      scanFiles(entry, listing);
    }
  }
});
```

这从`event.dataTransfer.items`中获取{{domxref("DataTransferItem")}}的列表，它们表示被放置的项目。然后我们调用{{domxref("Event.preventDefault()")}}来阻止事件在我们处理完后被再做处理。

现在是时候开始构建列表了。首先，通过设置{{domxref("Node.textContent", "listing.textContent")}}为空来清空列表。这让我们有一个空{{HTMLElement("ul")}}去插入目录条目。

然后我们遍历被放置项目的列表。对其中每一个，我们调用它的`webkitGetAsEntry()`方法来获得表示此文件的{{domxref("FileSystemEntry")}}。如果调用成功，我们会用`scanFiles()`处理此项目——如果它只是个文件，就添加到列表中，或者它是个目录，那么就进入其中。

### 结果

你可以在下面试试这个例子，来看到它是如何工作的。找一些文件和目录，把它们拖进来，然后查看输出的结果。

{{EmbedLiveSample('示例', 600, 400)}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [文件与目录条目 API](/zh-CN/docs/Web/API/File_and_Directory_Entries_API)
- {{domxref("DataTransferItem")}}
- {{domxref("FileSystemEntry")}}, {{domxref("FileSystemFileEntry")}}, and {{domxref("FileSystemDirectoryEntry")}}
- 事件：{{domxref("HTMLElement/dragover_event", "dragover")}}和{{domxref("HTMLElement/drop_event", "drop")}}
