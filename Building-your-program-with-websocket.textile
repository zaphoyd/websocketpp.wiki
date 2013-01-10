As WebSocket++ is a header only library all that is necessary to include it in your program is to include the WebSocket++ repository directory in your include path or alternatively, install the websocketpp code directory somewhere already in your include path.

h3. Required External Libraries

Your program will need to link to external libraries depending on what your build environment looks like. Below is a table of libraries that may be required along with descriptions of what triggers that requirement.

|Library|Required for|
|boost_system|Builds that use ASIO or build environments without std::error_code|
|boost_regex|Build environments without std::regex|
|boost_random|Client role only, build environments without std::random|
|libcrypto|Required for TLS socket component|
|libssl|Required for TLS socket component|
|libz|Required for compression extension support|
|libpthread|Required on posix for thread support|
|librt|Required on posix for high resolution timer support (some examples)|

h3. Creating a program that uses WebSocket++

WebSocket++ endpoints are created by choosing a role and a config. The role determines what sort of operations the endpoint is capable of performing. The config determines what shared components are used and what the default values are. WebSocket++ includes some default configurations you can use out of the box and you can customize them to suit your application. More information about exactly how you can set up your own configuration types: [[Configuring Endpoints]].

h4. Default Roles

|Role|Header|Features|Dependencies|
|websocketpp::server|websocketpp/server.hpp|Listen and process WebSocket connections|C++11 STL or Boost|
|websocketpp::client|Not included in repository yet|Create outgoing WebSocket connections|C++11 STL or Boost|

h4. Default Configs

|Config|Header|Features|Dependencies|
|websocketpp::config::core|websocketpp/config/core.hpp|Low dependency limited feature config with transport based on STL iostreams|C++11 STL|
|websocketpp::config::asio|websocketpp/config/asio_no_tls.hpp or websocketpp/config/asio.hpp|Medium dependency full featured config with Boost ASIO based transport|C++11 STL or Boost, lib boost_system, pthread|
|websocketpp::config::asio_tls|websocketpp/config/asio.hpp|Higher dependency full featured config with Boost ASIO based transport and TLS support|C++11 STL or Boost, libboost_system, pthread, libcrypto, libssl|
