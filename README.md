# Todo

- Add page logo
- Add build passing badges
- Add coverage badges

---

[Page Logo]

[Build passing badges][Coverage 100% badge]

LoopBack makes it easy to build modern applications that require complex integrations.

- Small, fast, powerful, extensible
- Generate real APIs with a single command
- Define your data and endpoints with OpenAPI
- No maintenance of generated code

# Usage

```ts
export class UserController {
  public async getUserByName(username: string): Promise<UserResponse> {
    const users = new UserRepository();
    const user = await users.findOne({where: {username: username}});
    if (!user) {
      throw createHttpError.NotFound(`User ${username} not found.`);
    }
    return new UserResponse(user);
  }
}
```

# Docs

- [[Tutorials and examples]]
>WIP
>- [Official Docs](http://loopback.io/doc/en/lb4/index.html)
>- API docs
- [[FAQ]]

# Team
<table>
<tr>
<td><a href="http://github.com/ritch">Ritchie Martori<img src="https://avatars2.githubusercontent.com/u/462228?v=3&s=60"></a></td>
<td><a href="http://github.com/raymondfeng">Raymond Feng<img src="https://avatars0.githubusercontent.com/u/540892?v=3&s=60"></a></td>
<td><a href="http://github.com/bajtos">Miroslav Bajtos<img src="https://avatars2.githubusercontent.com/u/1140553?v=3&s=60"></a></td>
<td><a href="http://github.com/crandmck">Rand McKinney<img src="https://avatars2.githubusercontent.com/u/2925364?v=3&s=60"></a></td>
<td><a href="http://github.com/superkhau">Simon Ho<img src="https://avatars1.githubusercontent.com/u/1617364?v=3&s=60"></a></td>
</tr>
</table>

[See all contributors](https://github.com/strongloop/loopback-next/graphs/contributors)

# Contributing

- [[Guidelines]]
- [[Join the team]]

# License

[MIT](https://github.com/strongloop/loopback-next/blob/master/LICENSE)