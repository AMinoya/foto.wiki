headers = {
    # Request headers
    'Content-Type': 'application/json',
    'Ocp-Apim-Subscription-Key': '',
}

params = urllib.parse.urlencode({
})

#Фото
body = '{\'URL\': \'http://mama-klub.ru/images/kosmetizka/kvadrat.jpg\'}'

`try:`
    `conn = http.client.HTTPSConnection('api.projectoxford.ai')`
    `conn.request("POST", "/emotion/v1.0/recognize?%s" % params, body, headers)`
    `response = conn.getresponse()`
    `data = response.read()`
    `print(data)`
    `conn.close()`
`except Exception as e:`
    `print("[Errno {0}] {1}".format(e.errno, e.strerror))`