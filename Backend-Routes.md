# Backend Routes
## HTML
* `GET /`
	* StaticPagesController#root
## API Endpoints
* `users`
	* `POST /api/users`
		* sign up
	* `GET /api/users/:userId/edit`
		* show user edit page
	* `PATCH /api/users/:userId`
		* update user info
* `session`
	* `POST /api/session`
		* login
	* `DELETE /api/session`
		* logout
* `patterns`
	* `GET /api/patterns`
		* return patterns with specified params
	* `GET /api/patterns/:patternId`
		* return pattern
	* `POST /api/patterns`
		* create pattern
	* `GET /api/patterns/:patternId/edit`
		* show pattern edit page
	* `PATCH /api/patterns/:patternId`
		* edit pattern
	* `DELETE /api/patterns/:patternId`
		* delete pattern
