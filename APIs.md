## Example Swift script

``import Foundation``

``// send a message to Hussein's tracker, you shoul recieve code 200 response``
``// replace "Hello world!\" with the message you want to send``

``let url = URL(string: "https://dashboard.hologram.io/api/1/devices/messages/158801/ced53f50a1abfe24d0daaa1144d6504f")!``

``var request = URLRequest(url: url)``
``request.httpMethod = "POST"``
``request.addValue("application/json", forHTTPHeaderField: "Content-Type")``

``request.httpBody = "{\n  \"data\": \"Hello world!\"\n}".data(using: .utf8)``

``let task = URLSession.shared.dataTask(with: request) { data, response, error in``
  ``if let response = response, let data = data {``
    ``print(response)``
    ``print(String(data: data, encoding: .utf8))``
  ``} else {``
    ``print(error)``
  ``}``
``}``

``task.resume()``


---------
## API [WIP]: https://ilost1.docs.apiary.io/#

-------
## Hologram API key

> There is no cost to send SMS messages to Hologram devices via API.

* personal org id: 11069
* api key: 4Jna5bmnzJSU45M7yAUCY1NTYfNbaz

-------

## Back-end repo (alpha)

> API is being developed here before being pushed to main repo

https://github.com/GSoft-Goldsmiths/iLost-Back-end-Alpha-stage
