---
title: Update Book form
slug: Learn_web_development/Extensions/Server-side/Express_Nodejs/forms/Update_Book_form
l10n:
  sourceCommit: d775e1249487f1a7ab9a8a031c70ca71bc892d63
---

{{PreviousMenu("Learn_web_development/Extensions/Server-side/Express_Nodejs/forms/Delete_author_form", "Learn_web_development/Extensions/Server-side/Express_Nodejs/forms")}}

この最後のサブ記事では、`Book` オブジェクトを更新するページを定義する方法を説明します。書籍を更新する際のフォーム処理は書籍を作成する場合とほとんど同じですが、`GET` ルートでデータベースの値を使ってフォームに初期値を入力する必要がある点が異なります。

## コントローラー — GET ルート

**controllers/bookController.js** を開きます。エクスポートされている `bookUpdateGet()` コントローラーメソッドを探し、次のコードに置き換えます。

```js
// GET で書籍更新フォームを表示
export const bookUpdateGet = async (req, res, next) => {
  // フォーム用に書籍、著者、ジャンルを取得
  const [book, allAuthors, allGenres] = await Promise.all([
    Book.findById(req.params.id).populate("author").exec(),
    Author.find().sort({ family_name: 1 }).exec(),
    Genre.find().sort({ name: 1 }).exec(),
  ]);

  if (book === null) {
    // 結果なし
    const err = new Error("Book not found");
    err.status = 404;
    return next(err);
  }

  // 選択済みのジャンルにチェックを入れる
  allGenres.forEach((genre) => {
    if (book.genre.includes(genre._id)) genre.checked = "true";
  });

  res.render("book_form", {
    title: "Update Book",
    authors: allAuthors,
    genres: allGenres,
    book,
  });
};
```

コントローラーは、更新対象の `Book` の ID を URL パラメーター（`req.params.id`）から取得します。
`Promise.all()` が返すプロミスを `await` して、指定された `Book` レコード（`genre` と `author` フィールドのデータを展開したもの）と、すべての `Author` および `Genre` レコードを取得します。

処理が完了すると、この関数は書籍が見つかったかどうかを確認し、見つからなかった場合はエラー "Book not found" をエラーハンドリングミドルウェアに送信します。

> [!NOTE]
> 書籍が見つからないことは検索としては**エラーではありません**が、このアプリケーションでは一致する書籍レコードが必ず存在するはずなのでエラーになります。上記のコードではコールバック内で (`book === null`) を検査していますが、クエリーに [`orFail()`](<https://mongoosejs.com/docs/api/query.html#Query.prototype.orFail()>)<sup>(英語)</sup> メソッドをチェーンしてつなげることも同様に可能です。

続いて、現在選択されているジャンルにチェックを入れ、`title`、`book`、すべての `authors`、すべての `genres` の変数を渡して **book_form.pug** ビューを描画します。

## Controller—post route

Find the exported `bookUpdatePost()` controller method, and replace it with the following code.

```js
// Handle book update on POST.
export const bookUpdatePost = [
  // Convert the genre to an array.
  (req, res, next) => {
    if (!Array.isArray(req.body.genre)) {
      req.body.genre =
        typeof req.body.genre === "undefined" ? [] : [req.body.genre];
    }
    next();
  },

  // Validate and sanitize fields.
  body("title", "Title must not be empty.")
    .trim()
    .isLength({ min: 1 })
    .escape(),
  body("author", "Author must not be empty.")
    .trim()
    .isLength({ min: 1 })
    .escape(),
  body("summary", "Summary must not be empty.")
    .trim()
    .isLength({ min: 1 })
    .escape(),
  body("isbn", "ISBN must not be empty").trim().isLength({ min: 1 }).escape(),
  body("genre.*").escape(),

  // Process request after validation and sanitization.
  async (req, res, next) => {
    // Extract the validation errors from a request.
    const errors = validationResult(req);

    // Create a Book object with escaped/trimmed data and old id.
    const book = new Book({
      title: req.body.title,
      author: req.body.author,
      summary: req.body.summary,
      isbn: req.body.isbn,
      genre: typeof req.body.genre === "undefined" ? [] : req.body.genre,
      _id: req.params.id, // This is required, or a new ID will be assigned!
    });

    if (!errors.isEmpty()) {
      // There are errors. Render form again with sanitized values/error messages.

      // Get all authors and genres for form
      const [allAuthors, allGenres] = await Promise.all([
        Author.find().sort({ family_name: 1 }).exec(),
        Genre.find().sort({ name: 1 }).exec(),
      ]);

      // Mark our selected genres as checked.
      for (const genre of allGenres) {
        if (book.genre.indexOf(genre._id) > -1) {
          genre.checked = "true";
        }
      }
      res.render("book_form", {
        title: "Update Book",
        authors: allAuthors,
        genres: allGenres,
        book,
        errors: errors.array(),
      });
      return;
    }

    // Data from form is valid. Update the record.
    await Book.findByIdAndUpdate(req.params.id, book, {});
    // Redirect to book detail page.
    res.redirect(book.url);
  },
];
```

This is very similar to the post route used when creating a `Book`.
First we validate and sanitize the book data from the form and use it to create a new `Book` object (setting its `_id` value to the id of the object to update). If there are errors when we validate the data then we re-render the form, additionally displaying the data entered by the user, the errors, and lists of genres and authors. If there are no errors then we call `Book.findByIdAndUpdate()` to update the `Book` document, and then redirect to its detail page.

## View

There is no need to change the view for the form (**views/book_form.pug**) as the same template works for both creating and updating the book.

## Add an update button

Open the **book_detail.pug** view and make sure there are links for both deleting and updating books at the bottom of the page, as shown below.

```pug
  hr
  p
    a(href=book.url+'/delete') Delete Book
  p
    a(href=book.url+'/update') Update Book
```

You should now be able to update books from the _Book detail_ page.

## What does it look like?

Run the application, open your browser to `http://localhost:3000/`, select the _All books_ link, then select a particular book. Finally select the _Update Book_ link.

The form should look just like the _Create book_ page, only with a title of 'Update book', and pre-populated with record values.

![The update book section of the Local library application. The left column has a vertical navigation bar. The right column has a form to update the book with a heading that reads 'Update book'. There are five input fields labeled Title, Author, Summary, ISBN, Genre. Genre is a checkbox option field. There is a button labeled 'Submit' at the end.](locallibary_express_book_update_noerrors.png)

> [!NOTE]
> The other pages for updating objects can be implemented in much the same way. We've left that as a challenge.

{{PreviousMenu("Learn_web_development/Extensions/Server-side/Express_Nodejs/forms/Delete_author_form", "Learn_web_development/Extensions/Server-side/Express_Nodejs/forms")}}
