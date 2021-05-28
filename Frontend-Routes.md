# Frontend Routes

* `/`
  * `Homepage`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/index`
  * `BusinessesIndex`
    * `BusinessesIndexItem`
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