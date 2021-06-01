# Frontend Routes

* `/`
  * `Homepage`
  * `Search`
  * `BusinessesIndex`
    * `BusinessesIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/index`

* `/businesses/:id`
  * `BusinessComponent`
    * `ReviewsIndex`
      * `ReviewsIndexItem`
* `/businesses/:id/reviews/new`
  * `ReviewFormNew`
* `/businesses/:id/reviews/:reviewId`
  * `ReviewFormShow`
* `/businesses/:id/reviews/:reviewId/edit`
  * `ReviewFormEdit`