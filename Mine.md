# Called for every client disconnecting
def client_left(client, server):
	print("Client(%d) disconnected" % client['id'])
	if client['id'] in clientID_to_device:
		device = clientID_to_device[client['id']]
		if not dataDict[device]['hasDraw']:
			error_end_test(client['id'])
		del clientID_to_device[client['id']]
	else:
		print("client id isn't exist")

# Called when a client sends a message
def message_received(client, server, message):
	if len(message) > 200:
		message = message[:200]+'..'
	print("Client(%d) said:" % (client['id']))
	print(message)
	if len(clientID_to_device) > MAXCLINET:
		print("the num of conneted client is out of MAXCLINET")
		return -1
	dealdata(client['id'],message)