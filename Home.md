<?php  if ( ! defined('BASEPATH')) exit('No direct script access allowed');
$config['css'] = array(
        1 => '//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css',
        2 => '//cdnjs.cloudflare.com/ajax/libs/font-awesome/4.1.0/css/font-awesome.min.css',
        3 => '//code.ionicframework.com/ionicons/1.5.2/css/ionicons.min.css',
        5 => view_app('a', 'css', 'morris/morris.css'),
        6 => view_app('a', 'css', 'jvectormap/jquery-jvectormap-1.2.2.css'),
        7 => view_app('a', 'css', 'datepicker/datepicker3.css'),
        8 => view_app('a', 'css', 'daterangepicker/daterangepicker-bs3.css'),
        9 => view_app('a', 'css', 'bootstrap-wysihtml5/bootstrap3-wysihtml5.min.css'),
        10 =>view_app('a', 'css', 'AdminLTE.css'),
        11 =>view_app('a', 'css', 'datatables/dataTables.bootstrap.css') 
        );

$config['js'] = array(
        1 => '//ajax.googleapis.com/ajax/libs/jquery/2.1.1/jquery.min.js',
        2 => '//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/js/bootstrap.min.js',
        3 => '//code.jquery.com/ui/1.11.1/jquery-ui.min.js',
        4 => '//cdnjs.cloudflare.com/ajax/libs/raphael/2.1.0/raphael-min.js',
        5 => view_app('a', 'js', 'plugins/morris/morris.min.js'),
        6 => view_app('a', 'js', 'plugins/sparkline/jquery.sparkline.min.js'),
        7 => view_app('a', 'js', 'plugins/jvectormap/jquery-jvectormap-1.2.2.min.js'),
        8 => view_app('a', 'js', 'plugins/jvectormap/jquery-jvectormap-world-mill-en.js'),
        9 => view_app('a', 'js', 'plugins/jqueryKnob/jquery.knob.js'),
        10 => view_app('a', 'js', 'plugins/daterangepicker/daterangepicker.js'),
        11 => view_app('a', 'js', 'plugins/datepicker/bootstrap-datepicker.js'),
        12 => view_app('a', 'js', 'plugins/bootstrap-wysihtml5/bootstrap3-wysihtml5.all.min.js'),
        13 => view_app('a', 'js', 'plugins/iCheck/icheck.min.js'),
        14 => 'https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js',
        15 => 'https://oss.maxcdn.com/libs/respond.js/1.3.0/respond.min.js',
        16 => view_app('a', 'js', 'AdminLTE/app.js'),
        17 => view_app('a', 'js', 'AdminLTE/dashboard.js'),
        18 => view_app('a', 'js', 'AdminLTE/demo.js'),
        19 => '//cdn.ckeditor.com/4.4.3/standard/ckeditor.js',
        20 => view_app('a', 'js', 'plugins/datatables/jquery.dataTables.js'),
        21 => view_app('a', 'js', 'plugins/datatables/dataTables.bootstrap.js'),
		22 => 'https://ajax.googleapis.com/ajax/libs/angularjs/1.1.5/angular.min.js')
        );