
Общая структура ответа:
{
	"code" : 200, //дублирует http-код
	"body" : {}, //полезная нагрузка. null, если ошибка
	"error" : "" //описание ошибки. null, если ошибки нет
}


GET /album/{album_id} - получить список альбома

{
	"id" : 30,
	"name" : "Carolus Rex",
	"releaseDate" : "01-01-2020",
	"isSingle" : false
	"musician" :
	{
		"id" : 29,
		"name" : "Sabaton"
	},

	"tracks" :
	[
		{
			"id" : 123,
			"name" : "The Lion from the North",
			"playsNumber" : 1000000,
			"isFavourite": false,
		},
		{
			"id" : 124,
			"name" : "Poltava",
			"playsNumber" : 1234567,
			"isFavourite": true,
		}
	]
}

GET /album/{album_id}/image Accept: image/* - получить обложку альбома

GET /playlist/{playlist_id} - получить плейлист

{
	"id" : 123,
	"author" : "my_nickname",
	"name": "My playlist",
	"tracks" :
	[
		{
			"id" : 125,
			"musician" : 
			{
				"id" : 29,
				"name" : "Sabaton"
			},
			"album":
			{
				"id" : 30,
				"name" : "Carolus Rex",
			},
			"name" : "Poltava",
			"playsNumber" : 1234567,
			favourite: false
		}
	]
}

GET /playlist/{playlist_id}/image Accept image/*  - получить изображение плейлиста


GET /favourite - получить список избранного
[
		{
			"id" : 125,
			"musician" : 
			{
				"id" : 29,
				"name" : "Sabaton"
			},
			"album":
			{
				"id" : 30,
				"name" : "Carolus Rex",
			},
			"name" : "Poltava",
			"playsNumber" : 1234567,
		}
	]

GET /track/{audio_id}/audio Accept: audio/mpeg3 - получить аудиофайл mp3

GET /audio/{audio_id}/genre - получить список жанров данного трека
[
	{
		"id" : 1,
		"name" : "Power-metal"
	},
	{
		"id" : 2,
		"name" : "Folk"
	}
]

GET /genre/{genre_id} - получить информацию о жанре
[
	{
		"id" : 1,
		"name" : "Power-metal",
		"description" : "ее рок"
	},
	...
]

GET /genre/{genre_id}/image Accept: image/* - получить изображение жанра

GET /musician/{musician_id} - получить информацию о музыканте

{
	"id" : 1,
	"name" : "Sabaton",
	"description" : "Sabaton is cool",
	"albums": 
	[
		{
			"id" : 123,
			"name" : "Carolus Rex",
			"releaseDate" "01-10-2013"
			"isSingle": false
		},
		...
	]
	"singles":
	[
		{
			"id" : 1232,
			"name" : "Bismarck",
			"releaseDate" "03-12-2023",
			"isSingle": true
		},
		...
	]
}

GET /musician/{musician_id}/image Accept: image/* - получить изображение музыканта

POST /playlist - создать плейлист
{
	"name" : "MyPlaylist"
}
Ответ:
{
	"id" : 1,
	"name" : "MyPlaylist"
}

PUT /playlist/{id}/image Accept: image/* - загрузить изображение плейлиста

PUT /playlist/{id} - изменить плейлист
{
	"name" : "My new playlist",
	"tracks" : 
	[
		{ 
			"id" : 1
		},
		{
			"id" : 2
		},
		...
	]
Ответ: см. GET /playlist/{playlist_id}

DELETE /playlist/{id} - удалить плейлист

GET /musicians?query=hochu_sabaton&limit=20&offset=100 - поиск музыкантов
[
	{
		"id" : 1,
		"name" : "Sabaton"
	},
	...
]

GET /albums?query=hochu_sabaton&limit=20&offset=100	- поиск альбомов
[
	{
		"id" : 2,
		"name" : "Carolus Rex",
		"musician" : 
		{
			"id" : 1,
			"name" : "Sabaton"
		}
	},
	...
]

GET /tracks?query=hochu_sabaton&limit=20&offset=100 - поиск треков
[
	{
		"id" : 125,
		"musician" : 
		{
			"id" : 29,
			"name" : "Sabaton"
		},
		"album":
		{
			"id" : 30,
			"name" : "Carolus Rex",
		},
		"name" : "Poltava",
		"playsNumber" : 1234567,
		favourite: false
	},
	...
]

GET /genres?query=hochu_sabaton&limit=20&offset=100 - поиск жанров
[
	{
		"id" : 1,
		"name" : "Power-metal"
	},
	{
		"id" : 2,
		"name" : "Folk"
	}
]


POST /register - регистрация
{
	"email" : "my@mail.ru",
	"nickname": "YegorR",
	"password": "12345"	//BASE64!
}

Ничего не возвращает в случае успеха

POST /login - аутентификация, создание JWT-токена
{
	"email" : "email@mail.ru",
	"password" : "12345"//BASE64!
}

Ответ: JWT-токен 

{
	"token" : "sda.as4dag.asda123f",
	"id" : 2,
	"nickname" : "YegorR",
	"admin": false
}


PUT /favourite - изменить список избранного
{
	"id" : 123, //id трека
	"favourite" : true 
}
Ответ: то же самое


GET /history?limit=20&offset=0 - получить список прослушенного
[
	{
		"id" : 125,
		"musician" : 
		{
			"id" : 29,
			"name" : "Sabaton"
		},
		"album":
		{
			"id" : 30,
			"name" : "Carolus Rex",
		},
		"name" : "Poltava",
		"playsNumber" : 1234567,
	},
	...
]

GET /album/{album_id}/reviews?limit=20&offset=0 - получить рецензии на альбом
[
	{
		"id" : 1234,
		"title" : "Sabaton круто",
		"nickname" : "YegorR",
		"text": "Sabaton - это очень крутая группа, они выпустили совершенный альбом. Изысканно."
	},
	...
]

POST /album/{album_id}/review - создать рецензию на альбом

{
	"title" : "Как же прекрасен новый альбом Rammstein",
	"text": "Кто бы что не говорил, но новый, седьмой альбом Rammstein получился прекрасным"
}

Ответ:

{
		"id" : 1234,
		"title" : "Как же прекрасен новый альбом Rammstein",
		"nickname" : "YegorR",
		"text": "Кто бы что не говорил, но новый, седьмой альбом Rammstein получился прекрасным"
}


PUT /musician/{musician_id}/subscription - изменить статус подписки на исполнителя

{
	"id": 123,
	"subscription": true
}

Ответ: то же самое

GET /subscription?brief=true - получить количество новых альбомов

{
	"number" : 6
}

GET /subscription?brief=false - получить список новых альбомов. Обнуляет переменную количества новых альбомов!

[
	{
		"id" : 123,
		"name" : "Carolus Rex",
		"releaseDate" "01-10-2013"
	},
	...
]

/// Доступно только администратору
GET /users - получить список пользователей
[
	{
		"id": 1,
		"nickname" : "YegorR",
		"email" : "email@mail.com",
		"is_admin": "false"
	},...
]

PUT /user/{user_id} - изменить права пользователя
{	"is_admin" : true }

Ответ:

{
	"id": 1,
	"nickname" : "YegorR",
	"email" : "email@mail.com",
	"is_admin": "true"
}


POST /musician - создать исполнителя

{
	"name" : "Sabaton",
	"description" : "Sabaton is cool"
}

Ответ:

{
	"id" : 1,
	"name" : "Sabaton",
	"description" : "Sabaton is cool",
	"albums": 
	[]
	"singles":
	[]
}

PUT /musician/{musician_id} - изменить исполнителя
{
	"name" : "Sabaton",
	"description" : "Sabaton is very cool"
}

Ответ:

{
	"id" : 1,
	"name" : "Sabaton",
	"description" : "Sabaton is very cool",
	"albums": 
	[
		{
			"id" : 123,
			"name" : "Carolus Rex",
			"releaseDate" "01-10-2013",
			"isSingle" : false
		},
		...
	]
	"singles":
	[
		{
			"id" : 1232,
			"name" : "Bismarck",
			"releaseDate" "03-12-2023",
			"isSingle" : true
		},
		...
	]
}

DELETE /musician/{musician_id} - удалить испонителя, а также все его альбомы и треки

POST /musician/{musician_id}/album - создать альбом

{
	"id" : 30,
	"name" : "Carolus Rex",
	"releaseDate" : "01-01-2020",
	"isSingle" : false,
	"musician" :
	{
		"id" : 29,
		"name" : "Sabaton"
	}
	"tracks" : [
		{"name" : "The Lion From the North"},
		{"name" : "Long Live the King"}
	]
}

Ответ:

{
	"id" : 30,
	"name" : "Carolus Rex",
	"releaseDate" : "01-01-2020",
	"isSingle" : false,
	"musician" :
	{
		"id" : 29,
		"name" : "Sabaton"
	},

	"tracks" :
	[
		{
			"id" : 123,
			"name" : "The Lion from the North",
			"playsNumber" : 0
		},
		...
	]
}

PUT /album/{album_id} - изменить альбом 
{
	"name" : "Carolus Rex",
	"releaseDate" : "01-01-2020",
	"isSingle" : false,
	"tracks" : [
		{
			"id" : 123,
			"name" : "The Lion from the North"
		},
		{
			"id" : null,
			"name" : "Lifetime at war"
		}
	]
}

Ответ:

{
	"id" : 30,
	"name" : "Carolus Rex",
	"releaseDate" : "01-01-2020",
	"isSingle" : false,
	"musician" :
	{
		"id" : 29,
		"name" : "Sabaton"
	},

	"tracks" :
	[
		{
			"id" : 123,
			"name" : "The Lion from the North",
			"playsNumber" : 10
		},
		{
			"id": 124,
			"name" : "Lifetime at war",
			"playsNumber" : 0
		}
	]
}

PUT /album/{album_id}/image - загрузить изображение альбома

PUT /musician/{musician_id}/image - загрузить изображение исполнителя

PUT /track/{track_id}/audio - загрузить аудио

DELETE /album/{album_id} - удалить альбом

POST /genre - создать жанра

{
	"name" : "Рок",
	"desciption" : "ee рок"
}

Ответ:

{
	"id" : 1,
	"name" : "Рок",
	"desciption" : "ee рок"
}

PUT /genre/{genre_id} - изменить жанр

{
	"name" : "Рок",
	"desciption" : "ee рок!!!"
}

Ответ:

{
	"id" : 1,
	"name" : "Рок",
	"desciption" : "ee рок!!!"
}

PUT /genre/{genre_id}/image - изменить изображение жанра

DELETE /genre/{genre_id} - удалить жанр

PUT /audio/{audio_id}/genre - изменить жанры трека

[
	{"id" : 1},
	{"id" : 3}
]	

Ответ:
[
	{
		"id" : 1,
		"name" : "Power-metal"
	},
	{
		"id" : 2,
		"name" : "Folk"
	}
]	


GET /report?genre=1&musician=2&from=22-11-2012&to=23-22-2012&limit=100 - создаёт отчёт
Accept: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet или application/json