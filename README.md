# BookOne

A web app for lending physical books: ask an owner for a book, borrow it, and give it back.

![The "My books" page of BookOne](docs/my-books.jpg)

Everyone lists the books they own. Other players can request them, both sides confirm each handover, and every loan is kept in a history.

**Status:** a team project from March and April 2019, no longer developed. It grew out of [Book](https://github.com/IliasSkourlas/Book), a terminal app with the same idea.

## How a loan works

1. **Request.** A player asks for a public book.
2. **Give.** The owner declines, or confirms handing it over.
3. **Receive.** The borrower confirms they have it. The loan is set to 14 days, shown as a countdown.
4. **Return.** The borrower asks to give the book back.
5. **Close.** The owner confirms it is home and leaves a reaction: a clap, a shovel, a treat or a poisonous cookie.

## What you can do

- Add, edit and hide your own books
- See all books, your books, and the books in your hand
- Follow open requests, and download your loan history
- See the reactions a player has received
- As an administrator, manage books, users and loans

## Built with

C#, ASP.NET MVC 5 on .NET Framework 4.7.2, Entity Framework 6, ASP.NET Identity, SQL Server, Bootstrap 3 and jQuery.

## Run it

You need Windows, Visual Studio with the ASP.NET workload, and SQL Server (the free Express edition is enough).

1. Open `BookOne/BookOne.sln` in Visual Studio and restore the NuGet packages.
2. In `BookOne/BookOne/Web.config`, check the `DefaultConnection` connection string. It expects SQL Server Express on your computer, so change it if yours is different.
3. In the Package Manager Console, run `Update-Database` to create the tables.
4. The setup adds one sample book, "The Running Man", without an owner. Delete that row from the `Books` table, because the page with all books fails while it is there.
5. Start the app and register. To become an administrator, give your user the role with id `3` in the `AspNetUserRoles` table.

## Known limits

- After you become a player, the app shows a "not found" page. Your details are saved, so go to `/Books` to continue.
- Clubs and chat were started but not finished.
- The app does not always check that a book or request belongs to you, so use it for learning and not as a public website.

## Team

[IliasSkourlas](https://github.com/IliasSkourlas), [sotosmaniac13](https://github.com/sotosmaniac13), [angeligk2](https://github.com/angeligk2) and [dkouroutis](https://github.com/dkouroutis)

## License

[MIT](LICENSE)
