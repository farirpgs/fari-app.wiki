It is possible that, depending on your internet service provider configuration, you might not be able to use Fari's online functionalities.

The reason for this is because Fari relies on something called peer-to-peer connections using WebRTC. 

To be able to establish the connection between the GM and the players, Fari uses a server to get the IP addresses of the GM and the players and once it has them, establishes a peer to peer connection between them.

But, it might be impossible for Fari to get the IP address of certain users.

# Reason

Taken from the documentation of PeerJS, the peer-to-peer library Fari uses: 

> A small percentage of users are behind symmetric NATs. When two symmetric NAT users try to connect to each other, NAT traversal is impossible and no connection can be made. A workaround is to proxy through the connection through a TURN server. - https://peerjs.com/docs.html

While PeerJS offers a free TURN server for the community, Fari cannot use it because it's linked to their free PeerJS Server which is often down because too many people use it and it reaches its concurrent user limit.

This is the reason why Fari uses it's own PeerJS Server.

# Solution

There are multiple solutions that Fari could use to fix this issue but they all come at a price, literally.

We could spin our own TURN server. Compared to the normal peer-to-peer scenario where users transfer their data between each other without any middleman, TURN servers are responsible for transferring all the data from one user to the other, which makes them very expensive to run. (min 400$ per year)

We could also use a real-time database like Google Firebase, but this could also end up being expensive (~1$ per GB transferred per month with a minimum of 10GB, so more than 100$ per year)

All of that said, we also need to consider the developer time / maintenance cost of maintaining those infrastructures.

# Other options

If someone in the community thinks there are other alternatives, I'm all ears.

For now, what I can say is that if you discover that yourself or friends can't connect to one another, you should look into using Fari's Offline Mode (for the GM) and share your screen with the rest of your friends.

http://fari.app/play-offline

# One last thing

It really saddens me to not be able to do more for this, but because Fari is free, and I'm mostly working alone on this, the money and the time investment required to be able to make Fari's online functionalities more reliable for everyone is too big.