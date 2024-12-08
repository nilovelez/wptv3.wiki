Form fields

* $_POST['wptvvideon'] // nonce

* wptv_video_title
* wptv_producer_username » wporg_username_exists( $_POST['wptv_producer_username'] )
* wptv_speakers
* wptv_event
* wptv_slides_url

* wptv_honey » honeypot

* wptv_video_wordcamp » This is a WC video
* wptv_uploaded_by
* wptv_email
* wptv_language
* wptv_date
* post_category // 'wptv_categories' ???
* wptv_producer_username
* wptv_event

* wptv_file


	$post_meta = array(
		'attachment_id'     => $attachment_id,
		'submitted_by'      => $anon_author,
		'submitted_email'   => $anon_author_email,
		'title'             => $video_title,
		'producer_username' => $producer_username,
		'speakers'          => $speakers,
		'event'             => $event,
		'language'          => $language,
		'categories'        => $categories,
		'description'       => $description,
		'slides'            => $slides,
		'ip'                => $ip,
		'recorded'          => $recorded,
	);