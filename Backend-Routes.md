# Backend Routes
## HTML
* `GET /`
	* StaticPagesController#root
## API Endpoints
* `users`
	* `POST /api/users`
		* sign up
        * `PATCH /api/users/:userId/edit`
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
	* `PATCH /api/patterns/:patternId`
		* edit pattern
	* `DELETE /api/patterns/:patternId`
		* delete pattern
