These options allow to customize the underlying Github platform.

| Key                                  | Values                                                       | Description                                                  | Constraint                 |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------- |
| `xatkit.github.username` | String | The account name used by the bot to connect to the Github API | Optional if `xatkit.github.oauth.token` is specified |
| `xatkit.github.password` | String | The account password used by the bot to connect to the Github API | Optional if `xatkit.github.oauth.token` is specified |
| `xatkit.github.oauth.token` | String | The oauth token used by the bot to connect to the Github API | Optional if `xatkit.github.username` and `xatkit.github.password` are provided |